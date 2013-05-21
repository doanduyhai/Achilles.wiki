 The entities has been designed to favor the reading tweets use case over deletion. Indeed, most of the time people create and read tweets, the tweet removal scenario is quite rare. This emphasises one of the most important requirement when working with **Cassandra**: **_you must adapt the entity modeling and design to your business use cases_** 


 With this in mind, below are the main use cases for a Twitter-like application, ordered by priority

1. **Read tweets**
2. **Write tweets**: there are fewer people writing than reading tweets
3. **Delete tweets**: very rare

With this in mind, we choose to duplicate as much as we can data for the read use-case to avoid multiple reads while fetching tweets in different lines.

 The write use-case is a little bit slower since we need to spread copies of tweets in different lines. But since **Cassandra** is very performant for write there will be no significant impact on perf.

 The delete use-case is the slowest in term of performance since we need to read indexes to remove each duplicated copies of the tweet being removed. However it is still acceptable because the removal use case is rare.


## User

```java
@Entity
@Table(name = "user")
public class User implements Serializable {
    private static final long serialVersionUID = 1L;

    @Id
    private String login;

    @Column
    private String firstname;

    @Column
    private String lastname;

    @JsonDeserialize(using = JsonDateDeserializer.class)
    @JsonSerialize(using = JsonDateSerializer.class)
    @Column
    private Date accountCreationDate;

    @Column
    private Counter tweetsCounter;

    private long tweetsCount;

    @Column
    private Counter friendsCounter;

    private long friendsCount;

    @Column
    private Counter followersCounter;

    private long followersCount;

    @Column
    private Counter mentionsCounter;

    private long mentionsCount;

    @Column(table = "timeline")
    private WideMap<UUID, Tweet> timeline;

    @Column(table = "userline")
    private WideMap<UUID, Tweet> userline;

    @Column(table = "favoriteline")
    private WideMap<UUID, Tweet> favoriteline;

    @Column(table = "mentionline")
    private WideMap<UUID, Tweet> mentionline;

    @JoinColumn(table = "friends")
    @ManyToMany
    private WideMap<String, User> friends;

    @JoinColumn(table = "followers")
    @ManyToMany
    private WideMap<String, User> followers;
    ...
}
```

 The user entity exposes 3 counters:

 * **tweetsCounter**: number of tweets created by the user
 * **friendsCounter**: number of people the user is following
 * **followersCounter**: number of people following the user
 * **mentionsCounter**: number of tweet in which the user is mentioned (good popularity indicator)

And several wide maps:

 * **timeline**: user timeline
 * **userline**: list of tweets created by the user
 * **favoriteline**: list of user' favorite tweets
 * **mentionline**: list of tweets in which the user has been mentioned
 * **friends**: list of people the user is following
 * **followers**: list of people following the user

> The wide maps for lines has the **Tweet** POJO as value. As you can notice, the **Tweet** object is duplicated in several lines. Indeed, the choice of denormalizing and duplicating data has a big impact on read performance.


There are also 4 primitive long fields to carry the counter values for serialization back to the front-end because the **Counter** type is a proxy.
 
 
## Tweet Index
```java
@Entity
@Table(name = "tweet_index")
public class TweetIndex implements Serializable {

    private static final long serialVersionUID = 1L;

    @Id
    private UUID id;

    @Column
    private Counter favoritesCount;

    @Column
    private Tweet tweet;

    @ManyToMany
    @Column(table = "tweet_user_timeline_index")
    private WideMap<String, String> timelineUsers;

    @ManyToMany
    @Column(table = "tweet_user_favoriteline_index")
    private WideMap<String, String> favoritelineUsers;

    @Column(table = "tweet_user_mentionline_index")
    private WideMap<String, String> mentionlineUsers;

    @Column(table = "tweet_tag_index")
    private WideMap<String, String> tags;
    ...
}
```

 The **TweetIndex**, as mentioned by its name, keeps an index on which line the tweet has been duplicated to remove when the original tweet is deleted.
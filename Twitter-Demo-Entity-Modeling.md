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

    @JsonIgnore
    @Column
    private Counter tweetsCounter;

    private long tweetsCount;

    @JsonIgnore
    @Column
    private Counter friendsCounter;

    private long friendsCount;

    @JsonIgnore
    @Column
    private Counter followersCounter;

    private long followersCount;

    @JsonIgnore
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
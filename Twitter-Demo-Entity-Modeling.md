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
public class User {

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

    ...
}
```

 The user entity exposes 4 counters:

 * **tweetsCounter**: number of tweets created by the user
 * **friendsCounter**: number of people the user is following
 * **followersCounter**: number of people following the user
 * **mentionsCounter**: number of tweet in which the user is mentioned (good popularity indicator)


There are also 4 primitive long fields to carry the counter values for serialization back to the front-end because the **Counter** type is a proxy.
 
 
## Tweet Index
```java
@Entity
@Table(name = "tweet")
public class Tweet {

    @Id
    private UUID id;

    @Column
    private Counter favoritesCount;

    @Column
    private TweetModel tweet;
   
}
```

 The **Tweet** entity exposes the `TweetModel` as a POJO and a dedicated counter `favoriteCount`.

<br/>
## Userline Entities

 To persist user friends and followers, we need clustered entities with an underlying wide row structure in **Cassandra**. 

 All userline entities extends the `AbstractUserLine` entity:

```java
public class AbstractUserLine {

    @EmbeddedId
    protected UserKey id;

    @JoinColumn
    @ManyToMany
    protected User user;

    public UserKey getId() {
        return id;
    }

    public void setId(UserKey id) {
        this.id = id;
    }

    public User getUser() {
        return user;
    }

    public void setUser(User friend) {
        this.user = friend;
    }
}

@Entity
@Table(name = "friends")
public class FriendLine extends AbstractUserLine {

    public FriendLine() {
    }

    public FriendLine(String userLogin, User friend) {
        this.id = new UserKey(userLogin, friend.getLogin());
        this.user = friend;
    }
}

@Entity
@Table(name = "followers")
public class FollowerLine extends AbstractUserLine {

    public FollowerLine() {
    }

    public FollowerLine(String userLogin, User follower) {
        this.id = new UserKey(userLogin, follower.getLogin());
        this.user = follower;
    }

}

@Entity
@Table(name = "followers_login")
public class FollowerLoginLine {

    @EmbeddedId
    private UserKey id;

    @Column
    private String follower;

    public FollowerLoginLine() {
    }

    public FollowerLoginLine(String userLogin, User follower) {
        this.id = new UserKey(userLogin, follower.getLogin());
        this.follower = follower.getLogin();
    }

    public UserKey getId() {
        return id;
    }

    public void setId(UserKey id) {
        this.id = id;
    }

    public String getFollower() {
        return follower;
    }

    public void setFollower(String follower) {
        this.follower = follower;
    }
}
``` 
The `FriendLine` and `FollowerLine` entities are clustered. The embedded id `UserKey` class has 2 components:

1. **userLogin** : login of current user
2. **login** : login of his friend/follower

As value, we have a `@JoinColumn` to an `User` entity

The `FollowerLoginLine` entity has the same embedded id but as value has a `String` type instead of `User` type. This entity is useful when we do not want to fetch the entire `User` entity, just the login of the followers. It saves us one multi-get slice query.


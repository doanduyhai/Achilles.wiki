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
```

The `FriendLine` and `FollowerLine` entities are clustered. The embedded id `UserKey` class has 2 components:

1. **userLogin** : login of current user
2. **login** : login of his friend/follower

As value, we have a `@JoinColumn` to an `User` entity

```java
@Entity
@Table(name = "followers_login")
public class FollowerLoginLine {

    @EmbeddedId
    private UserKey id;

    public FollowerLoginLine() {
    }

    public FollowerLoginLine(String userLogin, User follower) {
        this.id = new UserKey(userLogin, follower.getLogin());
    }

    public UserKey getId() {
        return id;
    }

    public void setId(UserKey id) {
        this.id = id;
    }  
}
```
The `FollowerLoginLine` entity has the same embedded id but is **value-less**. Indeed we only need to store follower login and it is part of the compound primary key.

 This entity is useful when we do not want to fetch the entire `User` entity, just the login of the followers. It saves us one multi-get slice query.

<br/>
## Tweetline Entities

 We need entities to index tweets for _userline_, _timeline_, _favoriteline_ and _mentionline_.

 The compound primary key for all those lines are:

 1. **userLogin**: login of the current user. This is the partition key
 2. **tweetId** : id of the tweet, clustering key

The value for those entities is the `TweetModel`

```java 
public class AbstractTweetLine {

    @EmbeddedId
    protected TweetKey id;

    @Column
    protected TweetModel tweetModel;

    public TweetKey getId() {
        return id;
    }

    public void setId(TweetKey id) {
        this.id = id;
    }

    public TweetModel getTweetModel() {
        return tweetModel;
    }

    public void setTweetModel(TweetModel tweetModel) {
        this.tweetModel = tweetModel;
    }
}

@Entity
@Table(name = "userline")
public class UserLine extends AbstractTweetLine {

    public UserLine() {
    }

    public UserLine(String login, TweetModel tweetModel) {
        this.id = new TweetKey(login, tweetModel.getId());
        this.tweetModel = tweetModel;
    }

}

@Entity
@Table(name = "timeline")
public class TimeLine extends AbstractTweetLine {

    public TimeLine() {
    }

    public TimeLine(String login, TweetModel tweetModel) {
        this.id = new TweetKey(login, tweetModel.getId());
        this.tweetModel = tweetModel;
    }
}

@Entity
@Table(name = "favoriteline")
public class FavoriteLine extends AbstractTweetLine {

    public FavoriteLine() {
    }

    public FavoriteLine(String login, TweetModel tweetModel) {
        this.id = new TweetKey(login, tweetModel.getId());
        this.tweetModel = tweetModel;
    }

}

@Entity
@Table(name = "mentionline")
public class MentionLine extends AbstractTweetLine {

    public MentionLine() {
    }

    public MentionLine(String login, TweetModel tweetModel) {
        this.id = new TweetKey(login, tweetModel.getId());
        this.tweetModel = tweetModel;
    }

}
```

 For the _tagline_, the entity is slighly different because the partition key for compoud primary key is the **tag** value and not **userId**.

```java
@Entity
@Table(name = "tagline")
public class TagLine {

    @EmbeddedId
    private TagKey id;

    @Column
    private TweetModel tweetModel;

    public TagLine() {
    }

    public TagLine(String tag, TweetModel tweetModel) {
        this.id = new TagKey(tag, tweetModel.getId());
        this.tweetModel = tweetModel;
    }

    public TagKey getId() {
        return id;
    }

    public void setId(TagKey id) {
        this.id = id;
    }

    public TweetModel getTweetModel() {
        return tweetModel;
    }

    public void setTweetModel(TweetModel tweetModel) {
        this.tweetModel = tweetModel;
    }
}

public class TagKey {

    @Column
    @Order(1)
    private String tag;

    @Column
    @Order(2)
    private UUID tweetId;
}
```

<br/>

## TweetLineIndex Entities

 Since we duplicate the `TweetModel` into each tweet line (_userline_, _timeline_, _favoriteline_, _mentionline_ & _tagline_) we need a way to find them back for tweet deletion.

 What we need is an inverse index which tells us **in which line a tweet has been spread**.

 The AbstractTweetLineIndex entity is designed for that purpose. It is a **value-less** clustered entity whose compound primary key `TweetIndexKey` components are:

 1. **tweetId**: the id of the tweet that has been spread
 2. **
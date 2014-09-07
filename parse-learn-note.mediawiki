api 学习笔记----------------------

In general, two arguments will be passed into cloud functions:
 
request - The request object contains information about the request. The following fields are set:
params - The parameters object sent to the function by the client.
user - The Parse.User that is making the request. This will not be set if there was no logged-in user.
 
response - The response object contains two functions:
success - This function takes an optional parameter which is the data to send back to the client. This object can be any JSON object/array and can contain a Parse.Object.
error - If called, signals that there was an error. It takes an optional parameter which will be passed to the client to provide a helpful error message.


js：

**//查找：**

Parse.Cloud.define("getOne", function(request, response) {

       // 定义一个对象,UmbrellaContribution是DB的表对象
    var Contribution = Parse.Object.extend('UmbrellaContribution');
    var query = new Parse.Query(Contribution);

    query.descending('createdAt');
    // 查找条件：Contribution 的字段是type，值为0的数据
    query.equalTo('type', 0);

    // 开始查询：
    query.find({
        success: function(results) {
            // 成功，返回json
            response.success(results);
        },
        error: function(error) {
            // 失败，返回提示信息
            response.error("fetch contributions failed!");
        }
    });
});



**// 查找个数：**

var GameScore = Parse.Object.extend("GameScore");
var query = new Parse.Query(GameScore);
query.equalTo("playerName", "Sean Plott");
query.count({
  success: function(count) {
    // The count request succeeded. Show the count
    alert("Sean has played " + count + " games");
  },
  error: function(error) {
    // The request failed
  }
});



**// insert,插入数据**
**// 定义一个对象,**

var GameScore = Parse.Object.extend("GameScore");
var gameScore = new GameScore();
 
**// 给新对象赋值**

gameScore.set("score", 1337);
gameScore.set("playerName", "Sean Plott");
gameScore.set("cheatMode", false);
 
**// 插入数据库**
gameScore.save(null, {
  success: function(gameScore) {
    // Execute any logic that should take place after the object is saved.
    alert('New object created with objectId: ' + gameScore.id);
  },
  error: function(gameScore, error) {
    // Execute any logic that should take place if the save fails.
    // error is a Parse.Error with an error code and description.
    alert('Failed to create new object, with error code: ' + error.message);
  }
});



**// 更新，update**
**// Create the object.**

var GameScore = Parse.Object.extend("GameScore");
var gameScore = new GameScore();
 
gameScore.set("score", 1337);
gameScore.set("playerName", "Sean Plott");
gameScore.set("cheatMode", false);
gameScore.set("skills", ["pwnage", "flying"]);
 
gameScore.save(null, {
  success: function(gameScore) {
    // Now let's update it with some new data. In this case, only cheatMode and score
    // will get sent to the cloud. playerName hasn't changed.

    // 新设置值，然后update
    gameScore.set("cheatMode", true);
    gameScore.set("score", 1338);
    gameScore.save();

    // 当多个客户端同时更新 score 的时候用这个，对于以上的用法就是多添加increment
    gameScore.increment("score"); 
    gameScore.save();
    
  }
});


**// delete, 删除 myObject**

myObject.destroy({
  success: function(myObject) {
    // The object was deleted from the Parse Cloud.
  },
  error: function(myObject, error) {
    // The delete failed.
    // error is a Parse.Error with an error code and description.
  }
});


**// 对象除了string，num，还可以嵌套 js的 array， object在 parse对象里。**

var number = 42;
var string = "the number is " + number;
var date = new Date();
var array = [string, number];
var object = { number: number, string: string };
 
var BigObject = Parse.Object.extend("BigObject");
var bigObject = new BigObject();
bigObject.set("myNumber", number);
bigObject.set("myString", string);
bigObject.set("myDate", date);
bigObject.set("myArray", array);
bigObject.set("myObject", object);
bigObject.set("myNull", null);
bigObject.save();





**//条件查询：**

多个query写在一起，相当于and连接
query.notEqualTo("playerName", "Michael Yabuti");
query.greaterThan("playerAge", 18);
// limit to at most 10 results
query.limit(10); 
// skip the first 10 results
query.skip(10); 
query.ascending("score");
query.descending("score");
// Restricts to wins < 50
query.lessThan("wins", 50);
 
// Restricts to wins <= 50
query.lessThanOrEqualTo("wins", 50);
 
// Restricts to wins > 50
query.greaterThan("wins", 50);
 
// Restricts to wins >= 50
query.greaterThanOrEqualTo("wins", 50);

// Finds scores from any of Jonathan, Dario, or Shawn
query.containedIn("playerName",
                  ["Jonathan Walsh", "Dario Wunsch", "Shawn Simon"]);
// 指定返回字段
query.select("score", "playerName");



**//or的用法：**

var lotsOfWins = new Parse.Query("Player");
lotsOfWins.greaterThan("wins", 150);
 
var fewWins = new Parse.Query("Player");
fewWins.lessThan("wins", 5);
 
var mainQuery = Parse.Query.or(lotsOfWins, fewWins);
mainQuery.find({
  success: function(results) {
     // results contains a list of players that either have won a lot of games or won only a few games.
  },
  error: function(error) {
    // There was an error.
  }
});



**//关系：一对一：**
**// Declare the types.**

var Post = Parse.Object.extend("Post");
var Comment = Parse.Object.extend("Comment");
 
// Create the post
var myPost = new Post();
myPost.set("title", "I'm Hungry");
myPost.set("content", "Where should we go for lunch?");
 
// Create the comment
var myComment = new Comment();
myComment.set("content", "Let's do Sushirrito.");
 
// Add the post as a value in the comment
myComment.set("parent", myPost);
 
// This will save both myPost and myComment
myComment.save();
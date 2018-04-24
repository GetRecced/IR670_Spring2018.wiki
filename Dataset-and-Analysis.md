<h2 style="color:blue;">Amazon App Dataset:</h2>

<p> We used the “Apps for Android” 5-core Dataset which  contains both product ratings and reviews. The dataset  contains 752,937 entries with 87,271 users and 13,209  products (mobile apps). The data is from Amazon.com  and has been collected by Julian McAuley, UCSD. </p>
<p> Below is the snippet of the data: </p>
<p>
<pre><code>{
"reviewerID": "A1N4O8VOJZTDVB", 
"asin": "B004A9SDD8", 
"reviewerName": "Annette Yancey", 
"helpful": [1, 1], 
"reviewText": "Loves the song, so he really couldn't wait to play this. A little less interesting for him so he doesn't play long, but he is almost 3 and likes to play the older games, but really cute for a younger child.", "overall": 3.0, 
"summary": "Really cute", 
"unixReviewTime": 1383350400, 
"reviewTime": "11 2, 2013"
}

{
"reviewerID": "A2HQWU6HUKIEC7", 
"asin": "B004A9SDD8", 
"reviewerName": "Audiobook lover \"Kathy\"", 
"helpful": [0, 0], 
"reviewText": "Oh, how my little grandson loves this app. He's always asking for \"Monkey.\" Grandma has tired of it long before he has. Finding the items on each page that he can touch and activate is endlessly entertaining for him, at least for now. Well worth the $.99.", "overall": 5.0, "summary": "2-year-old loves it", 
"unixReviewTime": 1323043200, 
"reviewTime": "12 5, 2011"
}
</code></pre>

</p>

<h2 style="color:blue;">Data Distribution:</h2>

About half of the items have ratings of 5.

Average rating is 3.96. 

As shown in the second graph, most of the items have ratings around or over 4.
<html>
<table>
    <tr><td><img src='https://github.com/GetRecced/IR670_Spring2018/blob/master/Images/Data%20Analysis/Overall_ratings_distribution.png'></td><td>
    <img src='https://github.com/GetRecced/IR670_Spring2018/blob/master/Images/Data%20Analysis/ratingsNumber_vs_averageRating.png'></td></tr>
</table>

<h3 style="color:blue;">User Rating Behavior and Item Rating Relationship:</h3>

<table>
  <tr>
    <td>On an average, an item has 57 ratings. </td>
    <td>On an average, a user rates about 9 items. </td>
  </tr>
</table>
<table>
    <tr><td><img src='https://github.com/GetRecced/IR670_Spring2018/blob/master/Images/Data%20Analysis/Overall_ratings_distribution.png'></td><td>
    <img src='https://github.com/GetRecced/IR670_Spring2018/blob/master/Images/Data%20Analysis/ratingsNumber_vs_averageRating.png'></td></tr>
    <tr><td>
![](https://github.com/GetRecced/IR670_Spring2018/blob/master/Images/Data%20Analysis/no_ratings_per_item.png)</td><td>
![](https://github.com/GetRecced/IR670_Spring2018/blob/master/Images/Data%20Analysis/no_ratings_per_user.png)
    </td></tr>
</table>
<style>
table {
    font-family: arial, sans-serif;
    border-collapse: collapse;
    width: 100%;
}

td, th {
    border: 1px solid #dddddd;
    text-align: left;
    padding: 8px;
}

tr:nth-child(even) {
    background-color: #dddddd;
}
</style>
</html>


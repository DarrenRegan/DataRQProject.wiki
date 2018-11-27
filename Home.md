**G00326934 - Data Representation & Querying Project - Darren Regan - Software Development Group C**
***
**First Install plugins you must install**
* npm install express body-parser
* npm install mongoose
* npm install bootstrap@3.3.7
* npm install rxjs-compat

***

**First Component - home -** Home is set as the default return page

**Second Component - playlist -** Contains Important parts of my app such as Array of Videos, onSelectVideo(),  onSubmitAddVideo(),  onUpdateVideoEvent(), onDeleteVideoEvent()

**Third Component - video-details -** Has all EventEmitters for whenever you click or update it will handle events by subscribing to an instance

**Fourth Component - video-list -** Component to display List of videos in playlist Component

***
## Examples of get, post, put & delete
_**Example get**_

Get request to localhost:3000/api/videos
, Mongoose find to find videos
, Execute method to either Error or list of Videos

> router.get('/videos', function(req, res){

>     console.log('Get Request for all Videos! ');
>     Video.find({})
>     .exec(function(err, videos){
>         if (err){
>             console.log("Error getting videos");
>         }else{
>             res.json(videos); //Returns JSON DATA TO http://localhost:3000/api/videos
>         }
>     }) });

_**Example get using findById**_

> router.get('/videos/:id', function(req, res){

>     //res.send('api works!');
>     console.log('Get Request for a Video with ID');
>     Video.findById(req.params.id)//requests id from web browser
>     .exec(function(err, video){
>         if (err){
>             console.log("Error getting videos");
>         }else{
>             res.json(video); //Returns JSON DATA TO http://localhost:3000/api/videos
>         }
>     }) });

_**Example post**_

Posts request to localhost:3000/api/video, follows Schema which is title, url, description.
Creates new object Video to save new information & call mongoose safe method to save to database

> router.post('/video', function(req, res){

>     console.log('Post a Video');
>     var newVideo = new Video();
>     newVideo.title = req.body.title;
>     newVideo.url = req.body.url;
>     newVideo.description = req.body.description;
>     newVideo.save(function(err, insertedVideo){
>         if (err){
>             console.log('Error saving Video');
>         }else{
>             res.json(insertedVideo);
>         }
>     }); });

_**Example put**_

Update Video by ID, FindByIDandUpdate updates after receiving requests using 3 forms

> router.put('/video/:id', function(req, res){

>     console.log('Update a Video');
>     Video.findByIdAndUpdate(req.params.id,
>     {
>         $set: {title: req.body.title, url: req.body.url, description: req.body.description}
>     },
>     {
>         new:true //if true method below returns new video details, if false shows old details
>     },
>     function(err, updatedVideo){
>         if(err){
>             res.send("Error Updating Video");
>         }else{
>             res.json(updatedVideo);
>         }
>     }
>     ); });

_**Example delete**_

Delete request using mongoose findByIdAndRemove

> router.delete('/video/:id', function(req, res){

>     console.log('Deleting a Video');
>     Video.findByIdAndRemove(req.params.id, function(err, deletedVideo){
>         if(err){
>             res.send('Error Deleting Video')
>         }else{
>             res.json(deletedVideo);
>         }
>     }); });



**Splash Screen**
![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/20180503001125766.png?token=AZhqevVd3vCzgiYjzjWP0Q3J0j4VqUOvks5a847HwA%3D%3D)

**Opening Home Page**

![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/firstWikipage.png?token=AZhqegZG3z5yJkgvTBoaTKJfbDFQG_zAks5a8i-hwA%3D%3D)

**Navbar** color set to color="primary"



<!-- Cards https://ionicframework.com/docs/components/#cards-->




***

**Weather Tab**
![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/WikiWeatherPage.png?token=AZhqegxVh4VVP3GBK6Y5ASDU4PFdxPByks5a85AAwA%3D%3D)

**Make a Provider Called Weather, get API key from website**



**_Example Code Icon + Location, Desc, Temp_**


**Example of taking in JSON data with a Strong tab**



**Code**


***
**Settings Tab**

![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/WikiSettingsPage.png?token=AZhqenX1zW3T_-2AOSfhjrti2xowczjrks5a85NPwA%3D%3D)

You can take City and State from this tab, it will use Ionic Storage and also change the data in weather tab once you press save changes.


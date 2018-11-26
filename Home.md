**G00326934 - Data Representation & Querying Project - Darren Regan - Software Development Group C**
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



1. Get a number between 1-100 using first and last name
1. Method will use charCodeAt method to return a numberI.E 'd' in Darren will return 100
1. This will combine firstName and lastName, convert to lowercase
1. Calculates number by Iterating over sum 0 increments by 1 loops and added letters.charCodeAt(i) to sum, so 'd' will add 100

**Splash Screen**
![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/20180503001125766.png?token=AZhqevVd3vCzgiYjzjWP0Q3J0j4VqUOvks5a847HwA%3D%3D)

**Opening Home Page**

![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/firstWikipage.png?token=AZhqegZG3z5yJkgvTBoaTKJfbDFQG_zAks5a8i-hwA%3D%3D)

**Navbar** color set to color="primary"
Using **Floating Inputs** for First Name and Last Name https://ionicframework.com/docs/components/#inputs
Using **displayFormat**="DD MMM, YYYY" and **ion-datetime** to ask user for date of birth
List ends
`firstName = '';
lastName = '';
dateOfBirth = '';` are created in home.ts


<!-- Cards https://ionicframework.com/docs/components/#cards-->

After the list i used Cards to display your Full Name with 
`<!-- Interpolation-->
      {{firstName || 'First Name '}} {{lastName || 'Last Name'}}`
Header size is changed using class="HeaderSize" by creating `    .HeaderSize{
        font-size: 225%;
    }` in home.scss

I then display dateOfBirth with class="Cardsize1"
`    <ion-card-content class="CardSize1">
      {{dateOfBirth || 'Y/M/D'}}
    </ion-card-content>`followed by displaying number method
`    <ion-card-content class="CardSize1">
      {{number || '1-100'}}
    </ion-card-content>`


***

**Weather Tab**
![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/WikiWeatherPage.png?token=AZhqegxVh4VVP3GBK6Y5ASDU4PFdxPByks5a85AAwA%3D%3D)

**Make a Provider Called Weather, get API key from website**

`export class WeatherProvider {`
  `//fab33af1eef90798`
  `apiKey = 'fab33af1eef90798';`
  `url;`

`  constructor(public http: HttpClient) {`
    `console.log('Hello WeatherProvider Provider');`
    `this.url = 'http://api.wunderground.com/api/'+this.apiKey+'/conditions/q';`
  `}`

  `getWeather(city, state){`
    `return this.http.get(this.url+'/'+state+'/'+city+'.json')`
  `}`
`}`

**_Example Code Icon + Location, Desc, Temp_**

  `<ion-grid *ngIf="weather">` Will display nothing in tab if data not correct

    `<ion-row>`
      `<ion-col width-50 offset-25>`
        `<h2 class="location">{{weather.display_location.full}}</h2>`
        `<div class="icon"><img src="{{weather.icon_url}}" alt=""></div>`
        `<h3 class="desc">{{weather.weather}}</h3>`
        `<h1 class="temp">{{weather.temp_c}}&deg;</h1>`
      `</ion-col>`
    `</ion-row>`
**Example of taking in JSON data with a Strong tab**

`<strong>Humidity: </strong> {{weather.relative_humidity}}`

**Code**

``this.weatherProvider.getWeather(this.location.city, this.location.state).subscribe(weather => {this.weather = weather["current_observation"]; });``

``  //Starts when compenents loaded`

  `ionViewWillEnter(){`

    `this.storage.get('location').then((val) =>{`
      `if(val != null){`
        `this.location = JSON.parse(val);`
      `} else {`
        `this.location = {` //Sets Default
          `city: 'Miami',`
          `state: 'FL'`
        `}`
      `}``

***
**Settings Tab**

![](https://raw.githubusercontent.com/DarrenRegan/G00326934/master/Images/WikiSettingsPage.png?token=AZhqenX1zW3T_-2AOSfhjrti2xowczjrks5a85NPwA%3D%3D)

You can take City and State from this tab, it will use Ionic Storage and also change the data in weather tab once you press save changes.

**Example Code**

` <form (ngSubmit)="saveForm()">`

`<ion-input [(ngModel)]="city" name="city" type="text"></ion-input>`

`<ion-input [(ngModel)]="state" name="state" type="text"></ion-input>`

`<button ion-button type="submit" block>Save Changes</button>`

`export class SettingsPage {
  city:string;
  state:string;`

`  **constructor(public navCtrl: NavController, private storage:Storage) {**

    this.storage.get('location').then((val) =>{
      if(val != null){
        let location = JSON.parse(val);
        this.city = location.city;
        this.state = location.state;
      } else {
        this.city = "Miami";
        this.state = 'FL';
      }
    });`

`  **saveForm(){**

    let location = {
      city: this.city,
      state: this.state
    }
    //console.log(location);
    this.storage.set('location', JSON.stringify(location));
    this.navCtrl.push(SettingsPage); **Switches to Weather Tab when you press save changes**
import { WeatherPage } from '../weather/weather'; has to be imported in settings.ts to work
  }
}`



The purpose of this document is to help you understand how Trakt interacts with the MediaPortal's skin engine. In this document you're going to find a general overview of how the plug-in is structured, the components that you, as a skinner should be interested in, and a list of available properties that you can use.

It's recommended that you use the **DefaultWide (16:9)** or **Default (4:3)** skin as a base which is installed with the release. It is written by the same people that write the plug-in, so if you are having trouble getting something to work right, refer to this skin.  

# Translations
You can make use any of the plugins string translations to create button menus, headings, labels etc. Syntax for translations are just simple skin properties in the form #Trakt.Translation._$(string)_.Label e.g.

**Property** | **English** |
:-----------|:------------|
\#Trakt.Translations.Friends.Label|Friends|
\#Trakt.Translations.Recommendations.Label|Recommendations|
\#Trakt.Translations.Trending.Label|Trending|
\#Trakt.Translations.Settings.Label|Settings|

There is a wide selection of translated strings to choose from, [here](https://github.com/Technicolour/Trakt-for-Mediaportal/blob/master/TraktPlugin/Resources/Languages/en-US.xml) is a complete list. Use the Field value in the skin property to get the translation you require.

# Fanart
Fading Fanart support has been added to the Trakt plugin, it is similar to how it works for TVSeries and MovingPictures plugins ie. two image controls using fanart properties. The plugin handles visibility of these controls and skinner should not manually add **visible** properties. The following tables describe how to use it for each window:

**Control ID** | **Control Type** | **Description** |
:-----------|:------------|:------------|
60|Image|Fanart Background #1
61|Image|Fanart Background #2

You can use **animation** properties to control the fading on **visible** and **hidden** conditions.

Each window uses different skin properties in the **texture** properties of the image controls:
### Calendar
**Property** | **Description**
:-----------|:------------|
\#Trakt.Calendar.Fanart.1|Fanart Background #1
\#Trakt.Calendar.Fanart.2|Fanart Background #2

### Friends
**Property** | **Description**
:-----------|:------------|
\#Trakt.Friends.Fanart.1|Fanart Background #1
\#Trakt.Friends.Fanart.2|Fanart Background #2

### Movie Recommendations
**Property** | **Description**
:-----------|:------------|
\#Trakt.RecommendedMovies.Fanart.1|Fanart Background #1
\#Trakt.RecommendedMovies.Fanart.2|Fanart Background #2

### Show Recommendations
**Property** | **Description**
:-----------|:------------|
\#Trakt.RecommendedShows.Fanart.1|Fanart Background #1
\#Trakt.RecommendedShows.Fanart.2|Fanart Background #2

### Movies Trending
**Property** | **Description**
:-----------|:------------|
\#Trakt.TrendingMovies.Fanart.1|Fanart Background #1
\#Trakt.TrendingMovies.Fanart.2|Fanart Background #2

### Shows Trending
**Property** | **Description**
:-----------|:------------|
\#Trakt.TrendingShows.Fanart.1|Fanart Background #1
\#Trakt.TrendingShows.Fanart.2|Fanart Background #2

### Movie Watch List
**Property** | **Description**
:-----------|:------------|
\#Trakt.WatchListMovies.Fanart.1|Fanart Background #1
\#Trakt.WatchListMovies.Fanart.2|Fanart Background #2

### Show Watch List
**Property** | **Description**
:-----------|:------------|
\#Trakt.WatchListShows.Fanart.1|Fanart Background #1
\#Trakt.WatchListShows.Fanart.2|Fanart Background #2

### Episode Watch List
**Property** | **Description**
:-----------|:------------|
\#Trakt.WatchListEpisodes.Fanart.1|Fanart Background #1
\#Trakt.WatchListEpisodes.Fanart.2|Fanart Background #2

Here is an example of Fanart support for Trending Movies:

    <control>
      <description>Fanart Background #1</description>
      <type>image</type>
      <id>60</id>
      <posX>0</posX>
      <posY>0</posY>
      <width>1280</width>
      <height>720</height>
      <texture>#Trakt.TrendingMovies.Fanart.1</texture>
      <animation effect="fade" time="300">visible</animation>
      <animation effect="fade" time="300" delay="300">hidden</animation>
    </control>
    <control>
      <description>Fanart Background #2</description>
      <type>image</type>
      <id>61</id>
      <posX>0</posX>
      <posY>0</posY>
      <width>1280</width>
      <height>720</height>
      <texture>#Trakt.TrendingMovies.Fanart.2</texture>
      <animation effect="fade" time="300">visible</animation>
      <animation effect="fade" time="300" delay="300">hidden</animation>
    </control>

# Common Properties
The following skin properties can be used throughout the trakt plugin windows:

**Property** | **Description**
:-----------|:------------|
\#itemcount|Raw value representing number of number of items in facade object|
\#selecteditem|Label of currently selected list item in facade|
\#selectedthumb|Texture of currently selected list item in facade|
\#Trakt.Items|This is an extension to the standard #itemcount property and is context sensitive based on what window is active e.g. 1 Episode, 2 Movies, 20 Friends etc|
\#Trakt.CurrentView|This is only available in Friends and Calendar, and represents the current view level e.g. Trakt Calendar - My Shows |

# GUI Windows
The Trakt plugin is made up of several GUI windows, one for each area of interest e.g. TV Calendar, Recommended Movies, Trending TV Shows etc. Here is a break down of the windows available:

**Name** | **Window ID** | **Skin File** | **Description** |
:-----------|:------------|:-------------|:-------------|
Main|87258|Trakt.Main.xml|Used as a launch pad to other trakt windows|
Calendar|87259|Trakt.Calendar.xml|Displays users TV Show Calendar (Premieres & My Shows)|
Friends|87260|Trakt.Friends.xml|Displays users Friends List and their TV Show\Movie Watch History|
Recommendations|87261|Trakt.Recommendations.xml|Used as a launch pad to movie and tvshow recommendation windows|
Show Recommendations|87262|Trakt.Recommendations.Shows.xml|Displays users TV Show Recommendations|
Movie Recommendations|87263|Trakt.Recommendations.Movies.xml|Displays users Movie Recommendations|
Trending|87264|Trakt.Trending.xml|Used as a launch pad to movie and tvshow trending windows|
Shows Trending|87265|Trakt.Trending.Shows.xml|Displays TV Shows currently Trending|
Movies Trending|87266|Trakt.Trending.Movies.xml|Displays Movies currently Trending|
Watch List|87267|Trakt.WatchList.xml|Used as a launch pad to movie, tvshow and episode Watch List windows|
Show Watch List|87268|Trakt.WatchList.Shows.xml|Displays users TV Shows in Watch List|
Episode Watch List|87269|Trakt.WatchList.Episodes.xml|Displays users Episodes in Watch List|
Movie Watch List|87270|Trakt.WatchList.Movies.xml|Displays users Movies in Watch List|
Settings|87271|Trakt.Settings.xml|Used as a launch pad to Setting windows|
Account Settings|87272|Trakt.Settings.Account.xml|Configuration of Account e.g. Signup/Login|
Plugin Settings|87273|Trakt.Settings.Plugins.xml|Configure plugins to enable on Sync/Scrobble|
General Settings|87274|Trakt.Settings.General.xml|Configure general plugin settings|
     
## Main
The main window **Trakt.Main.xml** should be used by skinners to create a menu structure (typically buttons) that allow users to get to each area of the plugin. There is no mandatory controls for this window. Each Button should use the MediaPortal button property **<hyperlink>** to launch each window. Plugin translations can be used for button labels.

## Calendar
The Calendar window allows you to Page through week-by-week (currently only forward in time) your personal tvshow calendar or display the upcoming premieres ie new shows about to air or returning series.

### Calendar Properties
**Property** | **Example** | **Description**
:-----------|:------------|:------------|
\#Trakt.Show.Imdb|tt0944947|IMDB id of show|
\#Trakt.Show.Tvdb|121361|TVDB id of show|
\#Trakt.Show.TvRage|77121|TVRage id of show|
\#Trakt.Show.Title|Game of Thrones|Title of Series|
\#Trakt.Show.Url|http://trakt.tv/show/game-of-thrones|Url to show on trakt.tv|
\#Trakt.Show.AirDay|Sunday|Day show airs on live tv|
\#Trakt.Show.AirTime|9:00PM|Time show airs on live tv|
\#Trakt.Show.Certification|TV-MA|MPAA Certification of show|
\#Trakt.Show.Country|USA|Country of Shows Network|
\#Trakt.Show.FirstAired|2011-04-17|Date the first episode of show aired on tv|
\#Trakt.Show.Network|HBO|Shows Broadcast Network|
\#Trakt.Show.Overview|Summers span decades. Winters can last a lifetime. And the struggle for the Iron Throne has begun.|Overview of show|
\#Trakt.Show.Runtime|60mins|Runtime of show on live tv|
\#Trakt.Show.Year|2011|Year that the first episode aired on tv|
\#Trakt.Show.FanartFileName|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Shows\Fanart\1395.jpg|Local Fanart Filename|
\#Trakt.Episode.Number|1|Episode Index|
\#Trakt.Episode.Season|1|Season Index|
\#Trakt.Episode.FirstAired|2011-04-17|Air date of episode|
\#Trakt.Episode.Title|Winter Is Coming|Title of episode|
\#Trakt.Episode.Url|http://trakt.tv/show/game-of-thrones/season/1/episode/1|Url of episode on trakt.tv|
\#Trakt.Episode.Overview|A Night’s Watch deserter is tracked down outside of Winterfell...|Overview of episode|
\#Trakt.Episode.Runtime|60mins|Runtime of episode|
#Trakt.Episode.EpisodeImageFilename|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Episodes\1395-940.jpg|Filename to local episode image|

### Skin Controls
The following skin controls are available for the Calendar window:

**Control Type** | **Control ID** | **Description**
:-----------|:------------|:------------|
Button|2|View button, controls user switching between My Shows and Premieres|
Facade|50|Displays contents of calendar entries|

**Note:** Label3 of facade is used to add Day Headers so you can distinguish between episodes and start of day. You may choose a different colour or make the font bold.

## Friends
The Friends window allows users to browse their list of friends in a facade list control, when they select a friend they can drill down to see the users Watched Movies and Episode History. **Note:** currently only the previous 5 items are supported. 

There are 3 different view levels in the Friends window, you can use the follwing skin properties to control the visibility of controls:

**Property** | **Possible Values** | **Description**
:-----------|:------------|:------------|
\#Trakt.View.Level|Friends, WatchedTypes or WatchedHistory|Indicates one of three levels the user is currently navigating|
\#Trakt.Selected.Type|Episodes or Movies|Indicates if user is in Movies or Episode Watched History, used in conjuction with **#Trakt.View.Level** property|

See this example which demostrates showing the Selected Episode Thumbnail when in Episode Watched History:

    <control>
      <type>image</type>
      <id>1</id>
      <posX>28</posX>
      <posY>254</posY>
      <height>200</height>
      <width>354</width>
      <keepaspectratio>yes</keepaspectratio>
      <zoom>yes</zoom>
      <texture flipY="true" diffuse="diffusemirrorwide.png">#selectedthumb</texture>
      <animation effect="fade" time="250" delay="0">WindowClose</animation>
      <animation effect="fade" time="250" delay="0">WindowOpen</animation>
      <visible>string.equals(#Trakt.View.Level,WatchedHistory)+string.equals(#Trakt.Selected.Type,episode)</visible>
    </control>

### Friend Properties
**Property** | **Example** | **Description**
:-----------|:------------|:------------|
\#Trakt.User.About|I love watching TV!|Description about yourself entered in trakt.tv user control panel|
\#Trakt.User.Age|21|Age of user|
\#Trakt.User.Avatar|http://vicmackey.trakt.tv/images/avatars/837.jpg|Url of users avatar|
\#Trakt.User.AvatarFileName|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Avatars\ltfearme.jpg|Local filename of stored avatar|
\#Trakt.User.Username|ltfearme|Username of user|
\#Trakt.User.FullName|Damien Haynes|Full name of user if entered online|
\#Trakt.User.Gender|Male|Gender of user|
\#Trakt.User.JoinDate|May 21st, 2011|Date signed up to trakt.tv|
\#Trakt.User.Location|Sydney|Geographical Location of user|
\#Trakt.User.Protected|False|Indicates if the user is marked as private|
\#Trakt.User.Url|http://trakt.tv/user/ltfearme|Url to users page on trakt.tv|

### Episode Watched History Properties
**Property** | **Example** | **Description**
:-----------|:------------|:------------|
\#Trakt.Show.Imdb|tt0944947|IMDB id of show|
\#Trakt.Show.Tvdb|121361|TVDB id of show|
\#Trakt.Show.TvRage|77121|TVRage id of show|
\#Trakt.Show.Title|Game of Thrones|Title of Series|
\#Trakt.Show.Url|http://trakt.tv/show/game-of-thrones|Url to show on trakt.tv|
\#Trakt.Show.AirDay|Sunday|Day show airs on live tv|
\#Trakt.Show.AirTime|9:00PM|Time show airs on live tv|
\#Trakt.Show.Certification|TV-MA|MPAA Certification of show|
\#Trakt.Show.Country|USA|Country of Shows Network|
\#Trakt.Show.FirstAired|2011-04-17|Date the first episode of show aired on tv|
\#Trakt.Show.Network|HBO|Shows Broadcast Network|
\#Trakt.Show.Overview|Summers span decades. Winters can last a lifetime. And the struggle for the Iron Throne has begun.|Overview of show|
\#Trakt.Show.Runtime|60mins|Runtime of show on live tv|
\#Trakt.Show.Year|2011|Year that the first episode aired on tv|
\#Trakt.Show.FanartFileName|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Shows\Fanart\1395.jpg|Local Fanart Filename|
\#Trakt.Episode.Number|1|Episode Index|
\#Trakt.Episode.Season|1|Season Index|
\#Trakt.Episode.FirstAired|2011-04-17|Air date of episode|
\#Trakt.Episode.Title|Winter Is Coming|Title of episode|
\#Trakt.Episode.Url|http://trakt.tv/show/game-of-thrones/season/1/episode/1|Url of episode on trakt.tv|
\#Trakt.Episode.Overview|A Night’s Watch deserter is tracked down outside of Winterfell...|Overview of episode|
\#Trakt.Episode.Runtime|60mins|Runtime of episode|
#Trakt.Episode.EpisodeImageFilename|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Episodes\1395-940.jpg|Filename to local episode image|

### Movies Watched History Properties
**Property** | **Example** | **Description**
:-----------|:------------|:------------|
\#Trakt.Movie.Imdb|tt0499549|IMDB id of movie|
\#Trakt.Movie.Certification|PG-13|MPAA certification of movie|
\#Trakt.Movie.Overview|A paraplegic marine dispatched to the moon Pandora on a unique mission becomes torn between following his orders and protecting the world he feels is his home.|Overview of movie|
\#Trakt.Movie.Released|December 18, 2009|Release date of movie|
\#Trakt.Movie.Runtime|162mins|Runtime of movie|
\#Trakt.Movie.Tagline|Return to Pandora|Tagline of movie|
\#Trakt.Movie.Title|Avatar|Title of movie|
\#Trakt.Movie.Tmdb|19995|TMDB id of movie|
\#Trakt.Movie.Trailer|http://www.youtube.com/watch?v=cRdxXPV9GNQ|Url to movie trailer|
\#Trakt.Movie.Year|2009|Year movie was released|
\#Trakt.Movie.PosterImageFilename|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Movies\Posters\1-300.jpg|Filename of local movie poster|
\#Trakt.Movie.FanartImageFilename|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Movies\Fanart\1.jpg|Filename of local movie fanart|

### Skin Controls
The following skin controls are available for the Friends window:

**Control Type** | **Control ID** | **Description**
:-----------|:------------|:------------|
Facade|50|Displays contents of calendar entries|

## Recommendations
The Recommendations window is used as a launching pad to Movie and TV Show recommendations. Skins should host button controls making use of **<hyperlink>** properties to launch each window. Plugin translations can be used for button labels. 

Skinners could also integrate these into other plugin skins e.g. MovingPictures and TVSeries Hidden Menu.

## Movie Recommendations
The movie recommendations window displays personal movie recommendations for the user.

### Skin Properties
**Property** | **Example** | **Description**
:-----------|:------------|:------------|
\#Trakt.Movie.Imdb|tt0499549|IMDB id of movie|
\#Trakt.Movie.Certification|PG-13|MPAA certification of movie|
\#Trakt.Movie.Overview|A paraplegic marine dispatched to the moon Pandora on a unique mission becomes torn between following his orders and protecting the world he feels is his home.|Overview of movie|
\#Trakt.Movie.Released|December 18, 2009|Release date of movie|
\#Trakt.Movie.Runtime|162mins|Runtime of movie|
\#Trakt.Movie.Tagline|Return to Pandora|Tagline of movie|
\#Trakt.Movie.Title|Avatar|Title of movie|
\#Trakt.Movie.Tmdb|19995|TMDB id of movie|
\#Trakt.Movie.Trailer|http://www.youtube.com/watch?v=cRdxXPV9GNQ|Url to movie trailer|
\#Trakt.Movie.Year|2009|Year movie was released|
\#Trakt.Movie.PosterImageFilename|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Movies\Posters\1-300.jpg|Filename of local movie poster|
\#Trakt.Movie.FanartImageFilename|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Movies\Fanart\1.jpg|Filename of local movie fanart|
\#Trakt.Movie.InCollection|true|Indicates if the user has this movie in his/her collection|
\#Trakt.Movie.InWatchList|true|Indicates if the movie is in the users Watch List|
\#Trakt.Movie.Rating|love|User rating of the movie, love or hate|
\#Trakt.Movie.Ratings.Icon|love|Site rating of the movie, if the rating is positive this is assigned as love otherwise hate. Skinners can use this to display a icon indicating the rating|
\#Trakt.Movie.Ratings.HatedCount|50|Number of people whom rated as hate|
\#Trakt.Movie.Ratings.LovedCount|500|Number of people whom rated as love|
\#Trakt.Movie.Ratings.Percentage|78|Percentage of people whom loved movie|
\#Trakt.Movie.Ratings.Votes|545|Number of people whom have voted|

### Skin Controls
The following skin controls are available for the Movie Recommendations window:

**Control Type** | **Control ID** | **Description**
:-----------|:------------|:------------|
Button|2|Layout button, controls layout of facade e.g. List, Small Icons, Filmstrip|
Facade|50|Displays the list of movie recommendations|

## Show Recommendations
The show recommendations window displays personal tv show recommendations for the user.

### Skin Properties
**Property** | **Example** | **Description**
:-----------|:------------|:------------|
\#Trakt.Show.Imdb|tt0944947|IMDB id of show|
\#Trakt.Show.Tvdb|121361|TVDB id of show|
\#Trakt.Show.TvRage|77121|TVRage id of show|
\#Trakt.Show.Title|Game of Thrones|Title of Series|
\#Trakt.Show.Url|http://trakt.tv/show/game-of-thrones|Url to show on trakt.tv|
\#Trakt.Show.AirDay|Sunday|Day show airs on live tv|
\#Trakt.Show.AirTime|9:00PM|Time show airs on live tv|
\#Trakt.Show.Certification|TV-MA|MPAA Certification of show|
\#Trakt.Show.Country|USA|Country of Shows Network|
\#Trakt.Show.FirstAired|2011-04-17|Date the first episode of show aired on tv|
\#Trakt.Show.Network|HBO|Shows Broadcast Network|
\#Trakt.Show.Overview|Summers span decades. Winters can last a lifetime. And the struggle for the Iron Throne has begun.|Overview of show|
\#Trakt.Show.Runtime|60mins|Runtime of show on live tv|
\#Trakt.Show.Year|2011|Year that the first episode aired on tv|
\#Trakt.Show.FanartFileName|C:\ProgramData\Team MediaPortal\MediaPortal\thumbs\Trakt\Shows\Fanart\1395.jpg|Local Fanart Filename|
\#Trakt.Show.InWatchList|true|Indicates if the show is in the users Watch List|
\#Trakt.Show.Rating|love|User rating of the movie, love or hate|
\#Trakt.Show.Ratings.Icon|love|Site rating of the show, if the rating is positive this is assigned as love otherwise hate. Skinners can use this to display a icon indicating the rating|
\#Trakt.Show.Ratings.HatedCount|50|Number of people whom rated as hate|
\#Trakt.Show.Ratings.LovedCount|500|Number of people whom rated as love|
\#Trakt.Show.Ratings.Percentage|78|Percentage of people whom loved movie|
\#Trakt.Show.Ratings.Votes|545|Number of people whom have voted|

### Skin Controls
The following skin controls are available for the Show Recommendations window:

**Control Type** | **Control ID** | **Description**
:-----------|:------------|:------------|
Button|2|Layout button, controls layout of facade e.g. List, Small Icons, Filmstrip|
Facade|50|Displays the list of show recommendations|
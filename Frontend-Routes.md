#### Components:  
`Root`  
&nbsp;&nbsp;&nbsp;`App`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`NavBar`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Primary Component)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Footer`  


#### Primary component routes:

`/`  
&nbsp;&nbsp;&nbsp;Homepage  
`/login`  
&nbsp;&nbsp;&nbsp;SessionForm  
`/signup`  
&nbsp;&nbsp;&nbsp;SessionForm  
`/users/:userId`  
&nbsp;&nbsp;&nbsp;Profile  
&nbsp;&nbsp;&nbsp;Annotations index  
`/top-tracks`  
&nbsp;&nbsp;&nbsp;Top Tracks Index  
`/tracks/new`  
&nbsp;&nbsp;&nbsp;New Track Form  
`/:artistName`  
&nbsp;&nbsp;&nbsp;Artist show  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Album index  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Track index  
`/:artistName/:albumName`  
&nbsp;&nbsp;&nbsp;Album show  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Track index  
`/:artistName/:albumName/:trackName`  
&nbsp;&nbsp;&nbsp;Track show  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Title header  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Lyrics  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Track info (sidebar)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Annotations index (sidebar)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Comments index  
`/:artistName/:trackName`  
&nbsp;&nbsp;&nbsp;Alternate track show  
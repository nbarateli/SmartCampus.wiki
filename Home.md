# SmartCampus 
### SmartCampus is a web-based infrastructure management/student support platform for [KB Campus](https://www.facebook.com/kbu.edu.ge/) 
### For server deployment we use [Apache Tomcat 9](https://tomcat.apache.org/download-90.cgi), [Java EE 6](http://docs.oracle.com/javaee/6/tutorial/doc/) and [Java 8](http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html)
### We use [ES6 ECMAScript 6](http://es6-features.org/#Constants) as our scripting language.

## SmartCampus Project: First Sprint
For the first sprint we made home page with 3 links and google sign in button (which does nothing else, but signs you in and signs you out). only one page is working yet: searching for rooms.

Searching for rooms page has search form on the left side, designed with bootstrap and css, which has all the specifications rooms have as search fields. when you press "search" it displays your search result on the right side of the same page (but the pages is refreshing at this point).

In search results each room is displayed as follows: number/name of the room, which is a link to the respective room's page and a button, which says "more information". If you click the button, information about this room will slide down. This information contains: floor, room type, number of seats, whether it can be booked or not and seat types.

The page for specific room contains all the information described above, plus schedule of lectures in this room.
 

In order to allow capitalization add all the letters but capitalized the the code. (See the how to add characters wiki).  
Then more of the code needs to be edited.  
In the encrypt method there is this at the bottom of it:  
```c++
for (char c : input) {
		place = findPlace(tolower(c));
		if (place != -1) { //-1 equals space.
			encryptedeMessage += scale.at(place);
		}
		else {
			encryptedeMessage += " ";
		}
	}
```
The line:
```c++
place = findPlace(tolower(c));
```
needs to be changed to:  
```c++
place = findPlace(c);
```
Then you are done! Capitalized letters will work!
Welcome to the Java-Apps wiki!
CW1 Assessment: Testing by Louie Woodford

## Introduction
This wiki page can be copied and used as a template for the testing evidence required for the first CO452 Assessment 2022.
Please make sure it has your name at the top and alter any of the content below.
Please remember if you do not show evidence of testing in this page then you will not get marks for any code that has not been tested.

## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Spotify or Apple Music. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.  
  
## Main Features
The application has the following features:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays

## Testing
Insert sufficient screen shots to illustrate that all the features work.

### Main Menu
![Main Menu Screenshot] https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish.PNG

### Main Menu Print All Songs
![Print All Songs Screenshot] https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish%205.PNG https://github.com/Geneticinsect/Java-Apps/blob/main/images/java%20finish%208.PNG

### Add Song
![Add Song Screenshot] https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish%201.PNG https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish%202.PNG https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish%203.PNG https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish%204.PNG

### Delete Song
![Delete Song Screenshot] https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish%206.PNG https://github.com/Geneticinsect/Java-Apps/blob/main/images/Java%20finish%207.PNG

### Print Top Songs
![Print Top Songs Screenshot]

### Black Box Tests on Menu Choice

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print All Song Called | Print All called | ok |
| Menu Choice | choice = 5 | Quit App | Return to menu | ok |



### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Knight of the wind"<br/>artist="Paul Derek"<br/>plays=45672 | Song added | ok | 

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | id = 9 | Song 9 removed |ok|  


### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 10 Songs Printed |   |   |
| Print Top Songs | plays = 1,000,000 | 2 Songs Printed |ok |   
| Print Top Songs | plays = 0 | 10 Songs Printed |ok |   
| Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed | needs work |

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. Improvement, Extension or limitation / Songs over a billion hits couldn't be recognized
2. Improvement, Extension or limitation / A system that could recognize artists could've been implemented
3. Improvement, Extension or limitation / 
4. Improvement, Extension or limitation /
5. Improvement, Extension or limitation /


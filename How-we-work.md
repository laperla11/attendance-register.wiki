To improve our productivity developers of the project are encouraged to follow these few rules:
***
## Stand up

As we are using the agile methodology through out the duration of the project, there is a stand up session every morning at 9:30mn. Developers are encouraged to share following this three major points:
  - What did i do yesterday ?
  - What were they obstacles ? Did i solve them or do i need assistance ?
  - On what will i be working today ?

## Morning Routine
Pull the code from the master, every morning before starting the code to make sure we all have the latest version of the code. 
```sh
git pull
```
make sure, on the local repository you are on the ** master branch ** before pulling.

## Naming a branch
To keep track on what we are doing and have chance to easily find the breaking point if we have one down the line is important to follow this naming convention for our branch:
  ** features/what-changes-did-i-make **

## Coding
Create a branch after you pulled the changes, please do not work on the master repository.
To create a branch :
```sh
git checkout -b features/what-changes-did-i-make 
```

## Pull Request after every change. 
Developer should push the code every time a change is made.
To add and commit at the same time
```sh
git commit -am 'What did i change'
```
to push 
```sh
git push origin
```

## Comments
Developers should heavily comment their code to make their logic easy to digest for others.
It is important to have a clear name for functions, classes and variables. 


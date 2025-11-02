# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:

```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

Add your response here...

The first collection of data uses an `array of objects` versus the second which uses an `object of objects`, these two are different due to the ways they can be accessed and **mutated**. For the array of objects the `values` can be accessed and mutated through their **index**.

### example:

```js
console.log(usersArray[0].username);
//lets you access and log 'Spongebob'
usersArray[0].username = "Gary";
//lets you access and change 'Spongebob' to 'Gary'
```

Now for the object of objects it's a little bit different, you would have to access the keys to get the values:

### example:

```js
console.log(usersObject.spongebob.username);
//lets you access and log the username for the spongebob key 'spongebob'
usersObject.spongebob.username = "Gary";
//lets you access and change the user name in the key spongebob to "Gary"
```

There are also implications when **_iterating_** through one of these. Since the array of objects is an array, you can easily loop through these with a regular `for loop` or even using `forEach` or any built in method that loops through an array. This makes it easier to mutate values and change data within these objects. For the object of objects you would need to use `Object.keys` to return the keys into an array to be able to iterate through, you would then be able to use a built in method.

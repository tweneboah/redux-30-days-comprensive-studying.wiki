# BOOKS-APP DOCUMENTATION
## DAY 1: Reducers: 
* Reducers are the state of your application
* Reducers are the functions that return a piece of state of your application
* Reducers must always return object
* For my books-app, I have two states: 1. A state that displays all the books 2. State that displays only one 
* We define the logic inside the reducer base on action type
  book, this means I will have two reducers, one for each state

```javscript  

export default function () {
    return [
        {title: 'Jesus'},
        {title: 'God is coming'},
        {title: 'No Jesus no Heaven 1'},
        {title: 'No Jesus no Heaven 2 ' },
        {title: 'No Jesus no Heaven 3 '}
    ]
}

```

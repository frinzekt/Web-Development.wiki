# React

## Tips and Tricks:
1. For **Footer** and **Header** + **Head**(Meta/CDN imports) Import
* Include both components into fragment component called **Layout**
eg.
```javascript
<Fragment>
        <Head />
          <Header />
          <div>{this.props.children}</div>
          <Footer />
      </Fragment>
```

Where `this.props.children` is the middle/elements between `<Layout>` and `</Layout>` when using as component

2. Use MaterialUI for design.
https://material-ui.com/

3. Use file structure of pages and components.
Learn to differentiate pages and components. This will help creating path router in express and helps file tracking in nextjs.

4. For Form Validation
* Store all inputs into the state and also errors
* When using multiple forms, initialize the default value of input as the corresponding value in the state
* `HandleChange = e =>{...}` (Use for All form verification) or handleChange = input => e => {} (Some verification)
This function should be passed to every input element using onChange event or other such as onBlur. Handlechange will change the state and also apply data validation (display error when possible)

Example of Input
```javascript
/* THE CLASSNAME IS MODIFIED AS ERRORR TO APPLY STYLES OF ERROR */
<input
                className={formErrors.firstName.length > 0 ? "error" : null} 
                placeholder="First Name"
                type="text"
                name="firstName"
                noValidate
                onChange={this.handleChange}
              />
```

Example of Error Presentation
```javascript
{formErrors.firstName.length > 0 && (
                <span className="errorMessage">{formErrors.firstName}</span>
              )}
```

Example of handleChange Function (input => e)
```javascript
handleChange = input => e => {
		//input refers to the type of element
		//What this does is setState of the setstate with the same name as the input with the target value
		this.setState({ [input]: e.target.value });
	};
```

_When using this, the first parameter `input` has to be entered as a parameter in the `onChange` event. The `e` or `event` is auto-parameter that will take the state of the current object._

Example of handleChange Function (e)
```javascript
handleChange = e => {
    e.preventDefault();
    const { name, value } = e.target;
    let formErrors = this.state.formErrors;

    switch (name) {
      case "firstName":
        formErrors.firstName =
          value.length < 3 ? "minimum 3 characaters required" : ""; // TERNARY STATEMENT display error or no error
        break;
      case "lastName":
        formErrors.lastName =
          value.length < 3 ? "minimum 3 characaters required" : "";
        break;
      case "email":
      //EMAIL REGEX (regular expression) - tester
        formErrors.email = emailRegex.test(value)
          ? ""
          : "invalid email address";
        break;
      case "password":
        formErrors.password =
          value.length < 6 ? "minimum 6 characaters required" : "";
        break;
      default:
        break;
    }

    this.setState({ formErrors, [name]: value });
  };
```

Example of HandleSubmit Event
```javascript
  handleSubmit = e => {
    e.preventDefault();

    if (formValid(this.state)) {
      console.log(`
        --SUBMITTING--
        First Name: ${this.state.firstName}
        Last Name: ${this.state.lastName}
        Email: ${this.state.email}
        Password: ${this.state.password}
      `);
    } else {
      console.error("FORM INVALID - DISPLAY ERROR MESSAGE");
    }
  };
```

Extension:
```javascript
const formValid = ({ formErrors, ...rest }) => {
  let valid = true;

  // validate form errors being empty
  // if val.length > 0 THEN EXECUTE valid=false
  //THIS PART COULD BE IMPLEMENTED IN THE PHASE OF THE HANDLECHANGE BY USING MULTIPLE LOGICAL STATEMENTS
  Object.values(formErrors).forEach(val => {
    val.length > 0 && (valid = false);
  });

  // validate the form was filled out
  //THIS IS NOT ALWAYS NEEDED
  Object.values(rest).forEach(val => {
    val === null && (valid = false);
  });

  return valid;
};
```

5. The top-level element / parent element in a component should have the same `className` as the component in order to have a convention of styles when necessary

# Why Do We Have To Bind Functions in Class Component or use Arrow Function For Auto-Bind?
> Summarizing from: [freecodecamp.org](https://www.freecodecamp.org/news/this-is-why-we-need-to-bind-event-handlers-in-class-components-in-react-f7ea1a6f93eb/#:~:targetText=When%20we%20bind%20the%20this,scope%20they%20are%20defined%20in.)

## How ‘this’ binding works in JavaScript
`this` binding works by binding to the default object encapsulated. For example

```js
var obj = {
 name: 'Saurabh',
 display: function(){
   console.log(this.name); // 'this' points to obj
  }
};

obj.display(); // Saurabh 
```
This works as intended, but when you do the following code. The `this` loses its context when its function is assigned to another variable
```js
var outerDisplay = obj.display;
outerDisplay(); // uh oh! global
```

## Solution
This could be solved using two main ways: (hard) bind the method/functions to the object or use an arrow function.

###  Hard Binding
By doing a hard bind, the `this` does not lose its context, but will always refer to where it was originally from. 

You could bind this in two ways: (See below)
```js
class Foo {
  constructor(name){
    this.name = name;
  }
  display(){
    console.log(this.name);
  }
}

var foo = new Foo('Saurabh');
foo.display = foo.display.bind(foo);
foo.display(); // Saurabh

var display = foo.display;
display(); // Saurabh
```

```js
class Foo {
  constructor(name){
    this.name = name
    this.display = this.display.bind(this);
  }
  
  display(){
    console.log(this.name);
  }
}

var foo = new Foo('Saurabh');
foo.display(); // Saurabh

var display = foo.display;
display(); // Saurabh
```

### Arrow Functions
Recall that arrow functions makes `this` lexically bounded which means that it will always refer to the global scope as the `this` value. For example, when used in a class `this` will always refer to the browser or window as if it is being entered into the console.

Two Ways:

**Without Event**
```js
class Foo extends React.Component{
  handleClick = () => {
    console.log(this); 
  }
 
  render(){
    return (
      <button type="button" onClick={this.handleClick}>
        Click Me
      </button>
    );
  }
} 

ReactDOM.render(
  <Foo />,
  document.getElementById("app")
);
```

**Without Event**
```js
class Foo extends React.Component{
 handleClick(event){
    console.log(this);
  }
 
  render(){
    return (
      <button type="button" onClick={(e) => this.handleClick(e)}>
        Click Me
      </button>
    );
  }
}

ReactDOM.render(
  <Foo />,
  document.getElementById("app")
);
```

# React Hooks

## Why?
> From: [Why React Hooks?](https://www.youtube.com/watch?v=eX_L39UvZes)
* Lifecycles
Originally, most of the time the lifecycles have related/duplicated logic of use
* Sharing Non-visual Logic
Most of the time, development of app does not only reuse visual logic, but also non-visual logic. This is particularly difficult when two components reuse the same process.

Eg. (can't think of an example right now)

**Some History:**
Feb. 11, 2015: "What if we had a function that takes component as argument and returns another class component (originally passed in) that contains all the logic that we want to share

Approach would be to create a Higher-Order Component that encapsulated all of the shared logic and passed loading and repos as props to whatever component needed it. (First problem)

```js
function withRepos (Component) {
  return class WithRepos extends React.Component {
    state = {
      repos: [],
      loading: true
    }
    componentDidMount () {
      this.updateRepos(this.props.id)
    }
    componentDidUpdate (prevProps) {
      if (prevProps.id !== this.props.id) {
        this.updateRepos(this.props.id)
      }
    }
    updateRepos = (id) => {
      this.setState({ loading: true })

      fetchRepos(id)
        .then((repos) => this.setState({
          repos,
          loading: false
        }))
    }
    render () {
      return (
        <Component
          {...this.props}
          {...this.state}
        />
      )
    }
  }
}
```

Now whenever we needd this shared logic we do this...

```js
// ReposGrid.js
function ReposGrid ({ loading, repos }) {
  ...
}

export default withRepos(ReposGrid)
```
```js
// Profile.js
function Profile ({ loading, repos }) {
  ...
}

export default withRepos(Profile)
```
But problems does not stop there... With more HOC (higher-order-component) it could lead to this (2nd Problem)
```js
export default withHover(
  withTheme(
    withAuth(
      withRepos(Profile)
    )
  )
)
```
It gets worse when you need to render it. (3rd Problem)
```js
<WithHover>
  <WithTheme hovering={false}>
    <WithAuth hovering={false} theme='dark'>
      <WithRepos hovering={false} theme='dark' authed={true}>
        <Profile 
          id='JavaScript'
          loading={true} 
          repos={[]}
          authed={true}
          theme='dark'
          hovering={false}
        />
      </WithRepos>
    </WithAuth>
  <WithTheme>
</WithHover>
```
### Summary of Problems
> * React is hella popular.
> * We use Classes for React components cause that’s what made the most sense at the time.
> * Calling super(props) is annoying.
> * No one knows how “this” works.
> * OK, calm down. I know YOU know how “this” works, but it’s an unnecessary hurdle for some.
> * Organizing our components by lifecycle methods forces us to sprinkle related logic throughout our components.
> * React has no good primitive for sharing non-visual logic.
> Now we need a new component API that solves all of those problems while remaining **simple, composable, flexible, and extendable**. Quite the task, but somehow the React team pulled it off.

> Sometimes, the elegant implementation is just a function. Not a method. Not a class. Not a framework. Just a function.
>
> - John Carmack. Oculus VR CTO.

### Solution
- Functional Components
- `useState()`
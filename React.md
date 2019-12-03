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
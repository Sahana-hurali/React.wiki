###   1. What is CSS Modules and Why do you need it?

* A CSS Module is a CSS file in which all class names and animation names are scoped locally by default.

CSS Modules let you write styles in CSS files but consume them as JavaScript objects for additional processing and safety. CSS Modules are very popular because they automatically make class and animation names unique so you don’t have to worry about selector name collisions.

#### Why should we use CSS Modules?
 With CSS Modules, it’s a guarantee that all the styles for a single component:
* Using CSS modules avoid namespace collision for CSS classes. 
* You can use the same CSS class in multiple CSS files. 
* You can confidently update any CSS file without worrying about affecting other pages. 
* Using CSS Modules generates random CSS classes when displayed in the browser.

***
### 2. Differentiate between Stateful and Stateless Component.

Stateful | Stateless
------ | ------ 
Smart Component | Dumb Component 
Have authority to change state | Do not have authority to change state 
A stateful component is always a class component. It is created by extending the React.Component class.| A stateless component is usually associated with how a concept is presented to the user.
Shorter messages | Requests are self contained (Every access may need translation) 
Open/close at Server side | Open/close at Client
Stateful protocol require server to save the status and session information|Stateless protocol does not require server to retain the server information or session details.
It has tight dependency between the Server and Client|There is no tight dependency between the Server and Client.


***
### 2. Differentiate between props and state?
Props | State
------ | ------ 
this.props.name|this.state.name
Props are immutable|States are mutable.
We can pass properties from parent component| We can define states in the component itself.
These are Read only|Write-able.
Parent component can be changed|Parent component can not be changed.
Updating from parent component|Self update via this.setState()

***
### 3. Limitation of PureComponent.

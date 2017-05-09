# SimplateJS
SimplateJS is a logic-less template system for JavaScript.  It weighs in at under 1KB and can be used when the big guys are way to much overhead or you just need something... well, simple.  There are no external dependencies. 

**Note:** Most of this functionality will not be needed with ES2015+ as this can be handled by [Template Literals and Tagged Template Literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals).

*****

## Table Of Contents
- [Installation](#installation)
- [Include In Your Project](#include-simplatejs-in-your-project)
- [API](#api)
    - [Set Method](#set-method)
    - [Has Method](#has-method)
    - [Get Method](#get-method)
- [Advanced Usage](#advanced-usage)
    - [Using a `script` tag](#using-script-tags)
    - [Advanced Template Usage](#advanced-template-usage)
- [More Info](#more-info)
- [License](#license)

<p>&nbsp;</p>

*****
## Installation

If you want to include SimplateJS in your project,  you can download the zip file and simply include `simplate.min.js` (*located in the `dist` folder*) in your build process.

Alternately, if you want to contribute to this project, you will need to do the following:

 - Make sure you have [NodeJS](https://nodejs.org) installed.  
 - Clone the repository 
 - From the command line, run `npm install` to install dev dependencies
 - Run `gulp` to start watching files for changes
 - Write code!

## Include SimplateJS in your project

Using CommonJS format (node, etc):
```javascript
var simplate= require('../dest/simplate');
```

Link to SimplateJS in your HTML:
```html
<script src="/path/to/simplate.min.js"></script>
```
<p>&nbsp;</p>


## API

SimplateJS has three methods: **get** , **set** and **has**.

### Set Method
You create a new template using the **set** method.  In most instances, you must use the **set** method to create a template before it can be accessed with the **get** or **has** methods (see [Advanced Usage](#using-script-tags) below for the exception).  The **set** method has two required parameters:

<table>
<thead><tr><th>Parameter</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td>Template Name</td><td>String</td><td>**Required** The name of the template.</td></tr>
<tr><td>Template</td><td>String</td><td>**Required** The contents of the template.</td></tr>
</tbody>
</table>
 
#### Examples

In the example below, the Template Name is `table.tr`and the template is `<tr><td>{{firstname}}</td><td>{{lastname}}</td></tr>`.  In the template itself, variables are surrounded by `{{` and `}}`.  These will be replaced by data values of the same name. 

```javascript
simplate.set( 'table.tr',  '<tr><td>{{firstname}}</td><td>{{lastname}}</td></tr>' );
```
So, using the above code, the `{{firstname}}` and `{{lastname}}` variables will be replaced with actual data that will be passed in via the **get** method. 

**Note**: It is not required to check if a template exists before using the **set** method.  However, if the template does already exist, it will be overwritten.

<p>&nbsp;</p>

### Has Method
You can check to see if a template already exists by using the **has** method to check if the Template Name has already been used.  This method will return a value of `true` if a template by the given name already exists and returns `false` if it does not.  This method is not often needed but is included for completeness.

The **has** method has one required parameter:

<table>
<thead><tr><th>Parameter</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td>Template Name</td><td>String</td><td>**Required** The name of the template.</td></tr>
</tbody>
</table> 

#### Examples

In this example, we will check to see if a Template exists with the name of `table.tr`:
```javascript
simplate.has( 'table.tr');
// true
simplate.has('doesntExist');
// false
```
<p>&nbsp;</p>

### Get Method

The **get** method is used to parse your template by (*optionally*) passing in a data object. This method returns a `string`that contains the results.
The **get** method takes two parameters only one of which is required:

<table>
<thead><tr><th>Parameter</th><th>Type</th><th>Description</th></tr></thead>
<tbody>
<tr><td>Template Name</td><td>String</td><td>**Required** The name of the template.</td></tr>
<tr><td>Data</td><td>Array( of Objects) / Object</td><td>The data to be passed to the template.</td></tr>
</tbody>
</table> 

**Note**: If the `Data` parameter is not included, the template itself will be returned. This would allow the user to manipulate the template manually.

### Examples

There are multiple ways to use the **get** method. The most common use-case is to use the template with an array of data objects.  SimplateJS will then parse the template against each data object and return the results once all of the objects have been parsed. Here is an example:

```javascript
// Sample data from API
var data = [
 {'firstname' : 'John', 'lastname' : 'Doe' },
 {'firstname' : 'Jane', 'lastname' : 'Doe' },
 {'firstname' : 'Jim', 'lastname' : 'Doe' }
];
var results = simplate.get( 'table.tr', data );
console.log( results );
// <tr><td>John</td><td>Doe</td></tr>
// <tr><td>Jane</td><td>Doe</td></tr>
// <tr><td>Jim</td><td>Doe</td></tr>
```

The second most common use-case is for parsing a single data object:

```javascript
var results = simplate.get( 'table.tr', {'firstname' : 'John', 'lastname' : 'Doe' } );
console.log( results );
// <tr><td>John</td><td>Doe</td></tr>
```

The least common use-case is to use the **get** method to just return the template.  This is useful if you want to manipulate the template manually.

```javascript
var tabletr = simplate.get('table.tr');
//<tr><td>{{firstname}}</td><td>{{lastname}}</td></tr>
tabletr = tabletr.replace('{{firstname}}','Gary').replace('{{lastname}}','Storey');
//<tr><td>Gary</td><td>Storey</td></tr>
```

**NOTE:** As of v`0.4.0` unrecognized values are left in the template.  This allows you to use the templates recursively and/or manipulate the results after you have used the **get** method.  See **Advanced Usage** below for more information.

<p>&nbsp;</p>

## Advanced Usage

### Using Script Tags

If SimplateJS is being used in a browser environment, you can store your templates inside of `<script>` tags.  When used in this manner, there are a couple of things to note:
- You do not use the **set** method to declare a template. 
- You can not use the **has** method to check for the existence of the template.
- You can only store one template per script tag.  

It is up to you whether you use SimplateJS in this way. Here is an example of how to create your template using a `<script>` tag:

```html
<script type="text/template" id="tableRow">
  <tr><td>{{firstname}}</td><td>{{lastname}}</td></tr>
</script>
```

**Note**: You should set the `type` attribute.  By default, the type will be interpreted as "text/javascript" and will try to execute the code.  In this example I have chosen to use "text/template" which will not be executed.

You can access the template using the **get** method and passing it the `id` of the element:

```javascript
var results = simplate.get( '#tableRow', { 'firstname' : 'John', 'lastname' : 'Doe' } );
console.log( results );
// <tr><td>John</td><td>Doe</td></tr>
```

### Advanced Template Usage

As mentioned above, unrecognized template variables are left in the returned template if there are no matching field names.  This allows the templates to be used recursively or to be manipulated manually after the template has been parsed.  Below is an example (*a rather contrived one but you get the point*):

```javascript
simplate.set( 'greetuser', '{{greeting}}, {{firstname}} {{lastname}}' );
var results = simplate.get('greetuser', { 'firstname' : 'Gary', 'lastname' : 'Storey'});
console.log( results );
// {{greeting}}, Gary Storey
simplate.set('finalgreeting', results);
results = simplate.get('finalgreeting', { 'greeting' : 'Hello' });
console.log( results );
// Hello, Gary Storey
```

<p>&nbsp;</p>

## More Info

Original article I wrote about this:

[http://garystorey.com/2015/02/24/super-simple-javascript-templating/](http://garystorey.com/2015/02/24/super-simple-javascript-templating/)

Here is an example online using the Star Wars API and simplate to display information:

http://codepen.io/garystorey/pen/QyJpbr

<p>&nbsp;</p>

## License

Code released under [MIT](https://opensource.org/licenses/MIT) license.  

### Coding style for javascript:

Follow the airbnb javascript coding style

Github link: https://github.com/airbnb/javascript

***

### Coding style for CSS:

How to write class names:

**.block** represents a global class name situated in App.css (they don't have a component name at the beginning)

**.ComponentName** represents the father class name for the component.

**.ComponentName__block** represents the higher level of an abstraction or component.

**.ComponentName__block__element** represents a descendent of **.ComponentName__block**.

**.ComponentName__block--modifier** represents a different state or version of **block**.

Component name should be PascalCase and the rest should be like this: class-name (replace space by "-")
Welcome to the wallet-tracker wiki!

# General Notes
* Try to avoid using `id` attribute. They are not really good for anything in Angular and it's hard to avoid collision when everything is in different components. 
* Try to nest components, so, for example, everything that's not login will get into the wallet tracker component.
* Don't create a login link, that's redundant. Just redirect to login if user is not authenticated.
* Don't use `href`, us `routerLink`. That will stop the page from reloading.
* Avoid nesting in `SCSS` because they are hard to override. 
* Don't create a wrapper for the all component (container). Use `:host` instead
* Don't write your scss like there made for a specific one used html. You want to be more flexible than that. Don't use id selectors, try to make sense with your structure. Try to use BEM methodology (or ideas from there)
* Try to think of the architecture of the project when writing styles. For example if `text-decorator: none` is a property that you want in all of your project, put it in the main styles file. 
* Don't use `var`. There is an explanation online why it might cause several bugs, which you can look up. It is recommended to use only const or let. const if the value will not be reassigned and let if it will. The let scope rules are different and usually saves you from unexpected bugs.
* It is customary to write 'myVar: myType' without any space before ':'.
* Try to seprate @Input / @Output from long logic functions, as the way it is in wallet-table.component.ts, it is really hard to read.
* Why is the mock works only if I'm on port 4200? You want to write your code to work independent from the port you're using.
Welcome to the wallet-tracker wiki!

# General Notes
* Try to avoid using `id` attribute. They are not really good for anything in Angular and it's hard to avoid collision when everything is in different components. 
* Try to nest components, so, for example, everything that's not login will get into the wallet tracker component.
* Don't create a login link, that's redundant. Just redirect to login if user is not authenticated.*Edit:* if you want to be able to switch users, just create a "switch user" link.
* Don't use `href`, us `routerLink`. That will stop the page from reloading.
* Avoid nesting in `SCSS` because they are hard to override. 
* Don't create a wrapper for the all component (container). Use `:host` instead
* Don't write your scss like there made for a specific one used html. You want to be more flexible than that. Don't use id selectors, try to make sense with your structure. Try to use BEM methodology (or ideas from there)
* Try to think of the architecture of the project when writing styles. For example if `text-decorator: none` is a property that you want in all of your project, put it in the main styles file. 
* Don't use `var`. There is an explanation online why it might cause several bugs, which you can look up. It is recommended to use only const or let. const if the value will not be reassigned and let if it will. The let scope rules are different and usually saves you from unexpected bugs.
* It is customary to write 'myVar: myType' without any space before ':'.
* Try to seprate @Input / @Output from long logic functions, as the way it is in wallet-table.component.ts, it is really hard to read.
* Why is the mock works only if I'm on port 4200? You want to write your code to work independent from the port you're using.
* Rethink your architecture: you've given Wallet-Table to much responsibilities - when after all it's just a table. I create an `action-manager` service, which will be responsible for managing all actions. The components needs to be responsible for calling the right methods on events, and listening to `action-manager` event to change the interface. (for example when `action-manager` emits "add transaction" you want to display the `wallet-action` component. I'll probably leave that task to you, but you should do it as soon as possibly since it's crucial for the app's scaleablity and readability.
* Why did you make actions as input setters? it's really unintuitive... when I see an input I accept it to represent a property of the component, even if you're doing something with a setter.
## Project Structure and Code Style

### General

Style guide for Angular 2: [https://angular.io/styleguide](https://angular.io/styleguide)

Ionic Developer Guide: [https://ionicframework.com/docs/](https://ionicframework.com/docs/)

All code should follow Angular 2 style guide. Also, all code in ts should pass lint(run `ng lint`).

Files related to Ionic should be generated through Ionic CLI.

### Naming

#### Files and Folders

For all files, use lowercase naming. Link words with `-`. File and folder names should describe its code exactly.

#### In Code

Use upper camel case for Class. Use lower camel case for fields and functions.

``` typescript
class Hero{
	id: number;
	fooFunction(){}
}
```

Also, use appropriate names for your fields and functions. They should directly describe their role.

Keep linting your code by using tslint for typescript code.

For SCSS, use scss-lint for linting, style is configured already in the project.

For HTML, we don't set restrictions. The only rule is: keep a good indentation for reading.

Beautify tools like `TypescriptFormatter`, `SassConvert`, `JS Beautify` are recommended for keeping clean code.

#### Comments

Commenting is not compelling, but recommended.

Comments shouldn't be the main part of the code. Let code itself explain what's happening.

Comment before functions is good, but not in functions.

**Use `TODO` in comments for unfinished work.**

## Collaboration Norms

We use slice branches for our development flow. Which is:

* Create new branch for all new slices(stories) from `develop` branch
* Each slice branch should only accomplish what the story of the slice describes
* All branches passed unit test will be merged into `develop` branch, for user testing
* A stable `develop` branch will be merged into `master` branch at the end of every sprite/milestone

## Testing

We use `Karma`, `Jasmine` and `Protractor` for unit testing and e2e testing.

## Known Bugs

When using live testing feature, Ionic won't pack cordova. Follow this [issue](https://github.com/ionic-team/ionic-app-scripts/issues/467) to solve it;
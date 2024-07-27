* Add more options for supporting code
  * mock
  * test
  * stories
* Add more filetypes ref: https://github.com/angular/angular-cli/tree/main/packages/schematics/angular
  * guard
  * interceptor
  * interface
* Add settings too mirror some of the angular-cli options  depending if there is demand 
  Ref: https://github.com/angular/angular-cli/blob/main/packages/schematics/angular/component/schema.json
  * boolean - Add stlyes
  * boolean - Add tests (jest spec)
  * boolean - Add storybook (.stories.ts)
  * viewEncapsulation? changeDetection?
* Add custom templates folder
* Add settings button to provide template folder
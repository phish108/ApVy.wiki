- Tags with the class screen have a data-view attribute for linking the view class. 

- The data-model attribute would inform the view which models they want to use. 

- The CoreApplication searches all model requests and isolates the individual models and instantiates each model. 

Example
```html
<div id="myview" class="screen" data-view="MyView" data-model="MyModel MyOtherModel"> 
<!-- ... -->
</div> 
```

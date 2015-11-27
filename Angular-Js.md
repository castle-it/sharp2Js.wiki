AngularJs
--
Our use cases revolved around using AngularJs and using models to manage the data in our services and directives allowing for easy newing up of models and having calculated fields of methods to use with the model.

We allow for simple wrapping of the objects if you need dependency injection as well as allowing for overriding object definitions down the tree of complex objects.

Simple Angular Dependency Wrapping
```JavaScript
(function () {
    angular.module('models.AddressInformation', []).factory('AddressInformation', AddressInformationModel);

    AddressInformationModel.$inject = [];

    function AddressInformationModel() {
        /**
         * @class AddressInformation
         * @description AddressInformation is a an object defined in C# code
         * @constructor
         */
        function AddressInformation(addressInformation) {
            if(!addressInformation)
                throw 'Cannot create a new AddressInformation: Please pass existing AddressInformation object or empty object to create new AddressInformation';
            models.AddressInformation.apply(this, [addressInformation]);
        }

        AddressInformation.prototype = models.AddressInformation.prototype;
        AddressInformation.prototype.constructor = AddressInformation;
        return AddressInformation;
    }
}());

(function(){
    angular.module('myApp.services', ['models.AddressInformation']).factory('addressService', addressService);
    addressService.$inject = ['AddressInformation'];
    function addressService(AddressInformation) {
    	var service = {
    		getDefaultAddressInformation: getDefaultAddressInformation
    	};
    	return service;
    	
    	function getDefaultAddressInformation() {
    		return new AddressInformation({
    			tags: ['New Address'],
    			zipCode: 27513
    		});
    	}
    }
}());
```
Extending Model Functionality, we use underscode '_' for any properties or methods generated in javascript code, not for any particular reason, just for pattern consistency and readability. Any '_myProperty' you then know is maintained by JS extentions.
```JavaScript
(function () {
    angular.module('models.AddressInformation', []).factory('AddressInformation', AddressInformationModel);

    AddressInformationModel.$inject = ['$filter'];

    function AddressInformationModel($filter) {
        /**
         * @class AddressInformation
         * @description AddressInformation is a an object defined in C# code
         * @constructor
         */
        function AddressInformation(addressInformation) {
            if(!addressInformation)
                throw 'Cannot create a new AddressInformation: Please pass existing AddressInformation object or empty object to create new AddressInformation';
            models.AddressInformation.apply(this, [addressInformation]);
            
            //Calculated fields 
            this.__defineGetter__('_googleMapsCityName', function () {
                return $filter('zipcodeToGoogleMapsCityName')(this.zipCode);
            });
            
            this._myVar = 'This is JS extensions';
        }

        AddressInformation.prototype = models.AddressInformation.prototype;
        AddressInformation.prototype.constructor = AddressInformation;
        AddressInformation.prototype.getValidationError = getValidationError;
        return AddressInformation;
        
        //validation requires atleast a name
        function getValidationError() {
        	if(!this.name)
        	    return 'Address Information requires a name.';
        	return null;
        }
    }
}());

(function(){
    angular.module('myApp.services', ['models.AddressInformation']).factory('addressService', addressService);
    addressService.$inject = ['AddressInformation', '$q', '$http'];
    function addressService(AddressInformation, $q, $http) {
    	var service = {
    		getDefaultAddressInformation: getDefaultAddressInformation,
    		saveAddressInformation: saveAddressInformation
    	};
    	return service;
    	
    	function getDefaultAddressInformation() {
    		return new AddressInformation({
    			tags: ['New Address'],
    			zipCode: 27513
    		});
    	}
    	
    	function saveAddressInformation(addressInformation) {
    		return $q(function(resolve, reject){
    			//cast into the JS object, just in case we are not
    			addressInformation = new AddressInformation(addressInformation);
    			var error = addressInformation.getValidationError();
    			if(error) {
    				reject(error)
    			} else {
    				$http();//.....
    			}
    		});
    	}
    }
}());
```

Sometimes you override child objects, such as Owner Information and need some JS extentions there as well, This can be achieved by using overrides as a second param to the javascript constructor

```JavaScript
(function () {
    angular.module('models.AddressInformation', ['models.OwnerInformation']).factory('AddressInformation', AddressInformationModel);

    AddressInformationModel.$inject = ['$filter', 'OwnerInformation'];

    function AddressInformationModel($filter, OwnerInformation) {
        /**
         * @class AddressInformation
         * @description AddressInformation is a an object defined in C# code
         * @constructor
         */
        function AddressInformation(addressInformation) {
            if(!addressInformation)
                throw 'Cannot create a new AddressInformation: Please pass existing AddressInformation object or empty object to create new AddressInformation';
                
            //use the angular defined object as the model when we create it as a dependency    
            var overrides = {
            	OwnerInformation: OwnerInformation
            }
            models.AddressInformation.apply(this, [addressInformation, overrides]);
            
            //Calculated fields 
            this.__defineGetter__('_googleMapsCityName', function () {
            	//HTML Binding <span>{{addressInformation._googleMapsCityName}}</span>
                return $filter('zipcodeToGoogleMapsCityName')(this.zipCode);
            });
            
            this._myVar = 'This is JS extensions';
        }

        AddressInformation.prototype = models.AddressInformation.prototype;
        AddressInformation.prototype.constructor = AddressInformation;
        AddressInformation.prototype.getValidationError = getValidationError;
        return AddressInformation;
        
        //validation requires atleast a name
        function getValidationError() {
        	if(!this.name)
        	    return 'Address Information requires a name.';
        	return null;
        }
    }
}());

(function () {
    angular.module('models.OwnerInformation', []).factory('OwnerInformation', OwnerInformationModel);

    OwnerInformationModel.$inject = ['$filter'];

    function OwnerInformationModel($filter) {
        /**
         * @class OwnerInformation
         * @description OwnerInformation is a an object defined in C# code
         * @constructor
         */
        function OwnerInformation(ownerInformation) {
            if(!ownerInformation)
                throw 'Cannot create a new OwnerInformation: Please pass existing OwnerInformation object or empty object to create new OwnerInformation';
            models.OwnerInformation.apply(this, [ownerInformation]);
            
            //Calculated fields 
            this.__defineGetter__('_fullName', function () {
                return this.firstName + ' ' + this.lastName;
            });
        }

        OwnerInformation.prototype = models.OwnerInformation.prototype;
        OwnerInformation.prototype.constructor = OwnerInformation;
        OwnerInformation.prototype.getValidationError = getValidationError;
        return OwnerInformation;
        
        //validation requires atleast a name
        function getValidationError() {
        	if(!this.firstName || !this.lastName)
        	    return 'Owner Information requires a first and last name.';
        	return null;
        }
    }
}());

(function(){
    angular.module('myApp.services', ['models.AddressInformation']).factory('addressService', addressService);
    addressService.$inject = ['AddressInformation', '$q', '$http'];
    function addressService(AddressInformation, $q, $http) {
    	var service = {
    		getDefaultAddressInformation: getDefaultAddressInformation,
    		saveAddressInformation: saveAddressInformation
    	};
    	return service;
    	
    	function getDefaultAddressInformation() {
    		return new AddressInformation({
    			tags: ['New Address'],
    			zipCode: 27513
    		});
    	}
    	
    	function saveAddressInformation(addressInformation) {
    		return $q(function(resolve, reject){
    			//cast into the JS object, just in case we are not
    			addressInformation = new AddressInformation(addressInformation);
    			var error = addressInformation.getValidationError();
    			if(!error) {
    				error = addressInformation.ownerInformation.getValidationError();
    			}
    			
    			if(error) {
    				reject(error)
    			} else {
    				$http();//.....
    			}
    		});
    	}
    }
}());
```
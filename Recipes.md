# Recipes


## Basics

### Decorators
+ `@model`
+ `@schema`
+ `@method`
+ `@statics`
+ `@virtual`
+ `@plugin`


### Simple @model, with @schema
```es6
@model( 'task' )
class Task extends mongoose.Schema {
    @schema
    schema() {
        // Declare Schema as normal
        return {
            name: String,
            owner: { type: mongoose.Schema.Types.Oid, ref: 'user' },
            completed: { type: Boolean, default: false },
            due: Date
        }
    }
};

export default Task;
```

### Using @method and @virtual
```es6
@model( 'User' )
class User extends mongoose.Schema {
    @schema
    schema() {
        return {
            firstName: String,
            lastName: String,
            geocode: mongoose.Schema.Types.Mixed
        }
    }

    @method
    findNearbyRestaurants( dist ) {
        let $position = this.get( '$position' );
        return POI.find({    
            geo: {
                $near: $position,
                $maxDistance: dist
            }
        }).limit( 10 ).exec();
    }

    @virtual( '$position' )
    geoPosition() {
        var {latitude,longitude} = this.get( 'geocode.location' );
        return [longitude,latitude];
    }
}
```

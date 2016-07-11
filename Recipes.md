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

### Using @plugin, @method, @virtual, and @statics,
```es6
import mongoose-deep-populate from 'mongoose-deep-populate';
let deep = mongoose-deep-populate( mongoose );

@model( 'user' )
@plugin( deep )
class User extends mongoose.Schema {
    @schema
    schema() {
        return {
            firstName: String,
            lastName: String,
            geocode: mongoose.Schema.Types.Mixed,
            friends: { type: mongoose.Schema.Types.Oid, ref: 'user' }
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

    @method
    friendsOfFriends() {
        return this.deepPopulate( 'friends friends.friends' ).exec();
    }

    @virtual( '$position' )
    geoPosition() {
        var {latitude,longitude} = this.get( 'geocode.location' );
        return [longitude,latitude];
    }

    @statics
    static Genders() {
        return ['Male', 'Female', 'Fluid', 'Flavor of the week'];
    }
}
```

### @Statics and P

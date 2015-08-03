## Options

### strict

> **Removed in ~1.0.0**

*Defaults to `false`*

When set to true, disallows DELETE all, POST with `idProperty` and PUT without `idProperty`.

### prefix
*Defaults to `/api`*

Path to prefix to the REST endpoints.

### version
*Defaults to `/v1`*

An API version that will be prefixed to the REST endpoints. 
if either `prefix` or `version` contain `/:id`, then that will be used as the location to search for the `id`. 

`version: 'v1/Entities/:id'` will generate `/api/v1/Entities/:id/<modelName>` and `/api/v1/Entities/<modelName>` for all pertinent methods.

### idProperty
*Defaults to `_id`*

Query on the given property.

### middleware
*Defaults to `[]`*

An express middleware or an array of express middlewares that will be used.

### prereq
*Defaults to `true`*

A function that takes the `req` object and returns or yields `true` or `false`. This function will be called for every POST, PUT and DELETE requests and send status code `403` on `false`.

**Example: require all POST, PUT and DELETE requests to be authenticated**
```javascript
restify.defaults({
  prereq: function(req) {
    if (req.isAuthenticated()) {
      return true;
    }

    return false;
  }
});
```

**Example: perform async logic**
```javascript
restify.defaults({
  prereq: function(req, cb) {
    MyModel.findOne({
      readOnly: true
    }, function(result) {
      cb(result ? true : false);
    });
  }
});
```

### access
A function that takes the req object and returns or yields 'public', 'private', or 'protected'. This function will be called for every GET POST and PUT request and filter out the appropriate fields

**Example: allow private access to administrators, otherwise public**
```javascript
restify.defaults({
  access: function (req) {
    if (req.user.isAdmin) {
      return 'private'
    }

    return 'public'
  }
})
```

**Example: perform async logic**
```javascript
restify.defaults({
  access: function (req, cb) {
    performAsyncOps(function () {
      cb('public')
    })
  }
})
```

### plural
*Defaults to `true`*

If `true`, does not pluralize the model's name.

### lowercase
*Defaults to `false`*

If `true`, calls `.toLowerCase()` on the model's name before generating the routes.

### name
*Defaults to the model's name*

If specified, this is used as the name of the endpoint.

### outputFn
A function with the signature `function(res, result)` that is used to output the result. `res` is a restify or express result object, `result` is the result that is returned from MongoDB.

**Example: truncating the result to set a hard limit on the number of documents to send back to the client**
```javascript
restify.defaults({
  outputFn: function(res, result) {
    if (result.length > 100) {
      result.length = 100;
    }
    res.status(200).json(result);
  }
});
```

### private
String of comma separated fields which are not to be returned by queries that do not have private access.

**Example**
```javascript
restify.defaults({
  private: 'top,secret,fields'
});
```

### protected
String of comma separated fields which are not to be returned by queries that have public access.

### postProcess
A middleware to be called after the response has been sent. It is only executed on success. If an error is sent to the client, this is not executed.

### lean
*Defaults to `true`*

If `false`, will not convert to returned values to plain old javascript objects. This is bad for performance, but it allows for returning virtuals, getters and setters.

### findOneAndUpdate
*Defaults to `true`*

If `false`, will first find documents by id and then call save. This allows mongoose validators to be called. For more information, read the Mongoose docs: http://mongoosejs.com/docs/api.html#model_Model.findByIdAndUpdate

### findOneAndRemove
*Defaults to `true`*

If `false`, will first find documents by `idProperty` and then call remove. This allows mongoose `post` and `pre` hooks to be called. For more information, read the Mongoose docs: http://mongoosejs.com/docs/api.html#model_Model.findOneAndRemove) 

### contextFilter
*Defaults to `cb(model)`*

Filter the result set before executing a request. 

**Example: filtering items based on req.user**
```javascript
restify.defaults({
  contextFilter: function(model, req, cb) {
    cb(model.find({
      user: req.user._id
    }));
  }
});
```

### postCreate
A function with the signature `function(res, result, done)` which is run after document creation.

### postDelete
A function with the signature `function(res, result, done)` which is run after document deletion.

### fullErrors

> **Removed in ~1.0.0**

*Defaults to `false`*

When an error occurs in mongoose, the full error object, if available, will be returned instead of just the HTTP status message.
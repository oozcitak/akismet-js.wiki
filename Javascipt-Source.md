This is the Javascript source code for version `0.0.6` of `akismet-js`.

```javascript
    var http = require('http');
    var qs = require('querystring');
    var util = require('util');
    
    
    /**
    * Initializes the Akismet object.
    * Blog url and API key are required.
    * Obtain your API key from http://akismet.com/signup/
    *
    * @constructor
    * @param options key/value pairs of settings
    *            blog: blog url must be a full URI, including http://
    *            apiKey: Akismet API key
    *            host: Akismet API URL, defaults to rest.akismet.com
    *            endPoint: Akismet API endpoint, defaults to apiKey.rest.akismet.com
    *            port: Akismet API server port, defaults to 80
    *            userAgent: The user agent string passed to Akismet API, defaults to 'Generic Node.js/1.0.0 | Akismet 2.4.0'
    *            charSet: The character set of comment texts, defaults to 'utf-8'
    *            debug: set to true to print debug information, defaults to false  
    */
    var Akismet = function Akismet(options) {
      this.blog = options.blog || '';
      this.apiKey = options.apiKey;
      this.host = options.host || 'rest.akismet.com';
      this.endPoint = options.endPoint || this.apiKey + '.' + this.host;
      this.port = options.port || 80;
      this.userAgent = options.userAgent || 'Generic Node.js/1.0.0 | Akismet 2.4.0';
      this.charset = options.charset || 'utf-8';
      this.debug = options.debug || false;
    
      this.keyClient = http.createClient(this.port, this.host);
      this.client = http.createClient(this.port, this.endPoint);
    }
    
    
    /**
    * Verifies the key.
    *
    * @callback (err, isValid - true or false)
    */
    Akismet.prototype.verifyKey = function(callback) {
      callback || (callback = function() {});
      options = { key: this.apiKey, blog: this.blog };
      this.postRequest(this.keyClient, '/1.1/verify-key', options, function(err, status, headers, body) {
        callback(err, (status >= 200 && status < 300 && body === 'valid' ? true : false));
      });
    };
    
    
    /**
    * Checks if a comment is spam.
    *
    * @callback (err, isSpam - true or false)
    */
    Akismet.prototype.checkSpam = function(options, callback) {
      callback || (callback = function() {});
      options.blog = this.blog;
      options.user_agent = this.userAgent;
      this.postRequest(this.client, '/1.1/comment-check', options, function(err, status, headers, body) {
        callback(err, (status >= 200 && status < 300 && body === 'true' ? true : false));
      });
    };
    
    
    /**
    * Submits a spam comment to Akismet.
    *
    * @callback (err)
    */
    Akismet.prototype.submitSpam = function(options, callback) {
      callback || (callback = function() {});
      options.blog = this.blog;
      options.user_agent = this.userAgent;
      this.postRequest(this.client, '/1.1/submit-spam', options, function(err, status, headers, body) {
        callback(err);
      });
    };
    
    
    /**
    * Submits a ham comment to Akismet.
    *
    * @callback (err)
    */
    Akismet.prototype.submitHam = function(options, callback) {
      callback || (callback = function() {});
      options.blog = this.blog;
      options.user_agent = this.userAgent;
      this.postRequest(this.client, '/1.1/submit-ham', options, function(err, status, headers, body) {
        callback(err);
      });
    };
    
    
    /**
    * Posts a request to the Akismet API server.
    *
    * @private
    * @callback (err, statusCode, headers, body)
    */  
    Akismet.prototype.postRequest = function(client, path, query, callback) {
      try {
        query = qs.stringify(query);
        var req = client.request('POST', path, {
          'host': client.host,
          'content-type': 'application/x-www-form-urlencoded; charset=' + this.charset,
          'content-length': query.length,
          'user-agent': this.userAgent
        });
        req.write(query);
        req.end();
        if (this.debug) {
          util.log('Request: ' + util.inspect(req));
        }
      
        req.on('response', function(res) {
          if (this.debug) {
            util.log('Response: ' + util.inspect(res));
          }
          res.setEncoding('utf-8');
          res.on('data', function(body) {
            callback(null, res.statusCode, res.headers, body);
          });
        });
      } catch (err) {
        callback(err);
      }
    };
    
    
    module.exports.client = function(options) {
      return new Akismet(options);
    };
```

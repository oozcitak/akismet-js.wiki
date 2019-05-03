**Creating the Client**

```javascript
    var akismet = require('akismet').client(options);
```
where `options` must include the blog url and Akismet API key. Rest of the `options` are optional and default values are as shown below:

<table>
  <thead>
    <tr>
      <th><sub>Name</sub></th>
      <th><sub>Description</sub></th>
      <th><sub>Default Value</sub></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><sub>blog</sub></td>
      <td><sub>Blog URL</sub></td>
      <td><sub>&lt;none&gt;</sub></td>
    </tr>
    <tr>
      <td><sub>apiKey</sub></td>
      <td><sub>Akismet API key</sub></td>
      <td><sub>&lt;none&gt;</sub></td>
    </tr>
    <tr>
      <td><sub>host</sub></td>
      <td><sub>Akismet API server</sub></td>
      <td><sub>rest.akismet.com</sub></td>
    </tr>
    <tr>
      <td><sub>endPoint</sub></td>
      <td><sub>API endpoint</sub></td>
      <td><sub><strong>apiKey</strong>.rest.akismet.com</sub></td>
    </tr>
    <tr>
      <td><sub>port</sub></td>
      <td><sub>Server port</sub></td>
      <td><sub>80</sub></td>
    </tr>
    <tr>
      <td><sub>userAgent</td>
      <td><sub>User agent string passed to the API server</sub></td>
      <td><sub>Generic Node.js/1.0.0 | Akismet/3.1.7</sub></td>
    </tr>
    <tr>
      <td><sub>charSet</sub></td>
      <td><sub>Text encoding</sub></td>
      <td><sub>utf-8</sub></td>
    </tr>
  </tbody>
</table>

For example:

```javascript
    var akismet = require('akismet').client({ 
      blog: 'http://my.blog.com', 
      apiKey: 'myakismetapikey123' 
    });
```

**Verifying the API Key**

```javascript
    akismet.verifyKey(callback);
```

where `callback` takes two arguments: `err` and `verified`. `verified` will be `true` if the API key was successfully verified.

<table>
  <thead>
    <tr>
      <th><sub>Name</sub></th>
      <th><sub>Description</sub></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><sub>callback</sub></td>
      <td><sub>The function to be called when the API returns. The function signature should be <code>callback = function(err, verified) {}</code> where <code>err</code> is an error string or <code>null</code> and <code>verified</code> is a boolean value.</sub></td>
    </tr>
  </tbody>
</table>

For example:

```javascript
    akismet.verifyKey(function(err, verified) {
      if (verified) 
        util.log('API key successfully verified.');
      else 
        util.log('Unable to verify API key.');
    });
```

**Checking for Spam**

```javascript
    akismet.checkComment(args, callback);
```

where `args` contain query string parameters as key/value pairs. `callback` takes two arguments: `err` and `spam`. `spam` will be `true` if the Akismet API identifies the comment as spam.

<table>
  <thead>
    <tr>
      <th><sub>Name</sub></th>
      <th><sub>Description</sub></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><sub>args</sub></td>
      <td><sub>key/value pairs of query string parameters as a JS object</sub></td>
    </tr>
    <tr>
      <td><sub>callback</sub></td>
      <td><sub>The function to be called when the API returns. The function signature should be <code>callback = function(err, spam) {}</code> where <code>err</code> is an error string or <code>null</code> and <code>spam</code> is a boolean value.</sub></td>
    </tr>
  </tbody>
</table>

For example:

```javascript
    akismet.checkComment({ 
        user_ip: '1.1.1.1', 
        permalink: 'http://www.my.blog.com/my-post',
        comment_author: 'spammer',
        comment_content: 'spamming your comments'
      }, function(err, spam) {
        if(spam)
          util.log('Spam caught.');
        else
          util.log('Not spam');
    });
```

**Sending Feedback to Akismet**

```javascript
    akismet.submitSpam(args, callback);
    akismet.submitHam(args, callback);
```

If the Akismet API returns false positives or false negatives you can send feedback to the API with these functions. Their usage is the same as `checkComment`. `args` contain query string parameters as key/value pairs. `callback` takes an `err` argument.

<table>
  <thead>
    <tr>
      <th><sub>Name</sub></th>
      <th><sub>Description</sub></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><sub>args</sub></td>
      <td><sub>key/value pairs of query string parameters as a JS object</sub></td>
    </tr>
    <tr>
      <td><sub>callback</sub></td>
      <td><sub>The function to be called when the API returns. The function signature should be <code>callback = function(err) {}</code> where <code>err</code> is an error string or <code>null</code>.</sub></td>
    </tr>
  </tbody>
</table>

For example:

```javascript
    akismet.submitSpam({ 
        user_ip: '1.1.1.1', 
        permalink: 'http://www.my.blog.com/my-post',
        comment_author: 'spammer',
        comment_content: 'spamming your comments'
      }, function(err) {
        util.log('Spam reported to Akismet.');
    });
```

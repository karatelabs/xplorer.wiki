<img height="600" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/712d5c3c-2307-4fd3-83c8-43c259bca003">

<div>&nbsp;</div>

Karate **Xplorer** makes calling HTTP APIs easy and fun - and you can chain multiple calls to tell a story.

One of the highlights is how you can view JSON as an easy-to-read grid. Karate Xplorer is a great way to show-off what your APIs can do to business users. You can also view payloads as raw-text, with syntax-coloring. 

Both `Request` and `Response` are shown side by side for convenience. You can add user-friendly labels to each API call for even better readability. Scripting support allows you to scale from simple hard-coded requests to dynamic URLs, headers and payloads and un-limited "chained" calls.

The application runs locally - which means that all your data is secure, you can test APIs that run on `localhost` or within your network, and you won't be blocked by [CORS restrictions](https://stackoverflow.com/a/10892392/143475).

Here is a summary of features:

* Call HTTP APIs without writing code
* View responses in user-friendly tabular form
* Quickly edit and re-try calls
* Save calls to share or re-play later
* Dynamically chain multiple calls
* Switch between environments
* Validate expected API behavior
* Document API workflows
* Save all data locally
* Easily install and run locally
* Call APIs on local-host or within your firewall

> [!NOTE] 
> For a detailed feature list and roadmap, refer to this page: [Features](https://github.com/karatelabs/karate-xplorer-public/wiki/Features)

<img width="1024" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/fbe68282-2af1-4a9e-8eea-aae0c5212736">

# Installing
Download the ZIP file corresponding to your OS from here: [v0.1.0-SNAPSHOT](https://github.com/karatelabs/karate-xplorer-public/releases/tag/v0.1.0-SNAPSHOT).

Right now versions for Mac (`darwin`) and Windows (`win32-x64`) are available. If you need a version not yet supported, please [contact us](https://www.karatelabs.io/contact-us).

Extract the ZIP into a directory of your choice. Windows users can directly click on `start.bat`. Windows may show a warning message, but accept the error and proceed. Mac users can open a terminal in the `karate-xplorer` folder and run `./start`.

By default the web-app starts on port 8090. You can go to this URL to start using Karate Xplorer: [http://localhost:8090](http://localhost:8090).

If the application does not start because port 8090 is in use, you can change the port by passing a number as a command-line argument. Windows users can open a `cmd` window, change directory to `karate-xplorer` and do this to use port 9000: `start 9000`.

Mac users can do this: `./start 9000`.

Click on `Load / Save` on the top menu-bar to experience built-in samples that show you the power of Karate Xplorer. 

# Simple Requests

Click on `Run` (to run all requests) or the ⏯️ play button to step through the calls one at a time. You can set the URL, Path and HTTP Method. The body can edited as plain-text, and there is syntax support for JSON.

<img width="602" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/73b2bbf7-a16e-4812-93f7-0d27a8d1b872">

# Chaining

Chaining can be done by directly referring to specific parts of the previous response. This can be done using expressions in this form: `${response.body.someName}`.

For example, here we use a value from the previous response as a path parameter. The placeholder-substitution system uses the "dollar" and "curly braces" convention, for example: `${foo}`

<img width="586" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/faae1d95-ce24-4955-955a-11c0a43374b1">

# Placeholders

Placeholder substitution is supported for all the following:

URL | Path | Body | Headers | Params

Examples of how you can dynamically set headers are shown below:

<img width="581" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/d73cc7b4-2735-4246-8ca7-dc9be73d003b">

Header manipulation is essential for getting past many authorization schemes.

Here below are examples of how to shape query parameters:

<img width="594" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/6e840c1e-e59f-4fbe-a60b-f089e133aba5">

# Advanced Scripting

You can "save" data that persists for the whole sequence. This is commonly needed to perform CRUD via REST-ful HTTP calls.

For example you can use the `After` section to evaluate expressions. These are small snippets of simple JavaScript. Here we save `id` and `booking` for future reference. Note that the `booking` comes from the `request` ! This avoids the need for extensive cut-and-paste and can save you a lot of time.

<img width="575" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/cba81de7-a602-4ee5-8e1c-2e46887437ef">

# JSON Manipulation

Here we are updating JSON by evaluating an expression. We change one value within the `booking` payload in the `Before` section.

<img width="576" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/b9b70301-e2c8-4c45-8ead-c50c1cb3a223">

# JSON Re-Use

Karate Xplorer has a short-cut to insert a variable into a payload or anywhere expressions are supported. 
* If an expression is enclosed in round-brackets, it will be converted to JSON at run-time.
* The expression has to begin and end with round-brackets

This is most commonly used to set the `Request`:`Body`.

See how easy it is to re-use a variable that happens to be JSON. Look at the `Body` below set to `(booking)`.

<img width="570" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/2b2a2d0c-b0e3-49d7-94bf-f8220ae5485b">

# Embedded Expressions

Coming Soon, support for Karate-style [JSON templating](https://github.com/karatelabs/karate#embedded-expressions) via variable substitution - for e.g. `{ foo: '#(bar)' }`

# Global Variables

You can add multiple variables that will be initialized at the start of a run. The `configUrl` is a "special" variable that will be used as a "default" if no URL is provided for an individual call. You can mix and match for convenience. For example you can change the URL for one single request, experiment with it and then change it back (or have it empty).

<img width="851" alt="image" src="https://github.com/karatelabs/karate-xplorer-public/assets/915480/7bfcdbb5-8e34-4375-b6ca-4df42ec4e3e1">

# JS Functions

Coming Soon
 
# Environment Switching

Coming Soon

# Saving Files

Coming Soon

# Import

Coming Soon

# Export

Coming Soon
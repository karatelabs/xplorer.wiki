<img height="550" alt="image" src="https://github.com/user-attachments/assets/6924383b-5826-4c63-8124-23d42276665f">

<div>&nbsp;</div>

**Xplorer** makes calling HTTP APIs easy and fun - and you can chain multiple calls to tell a story. [Watch Video 1](https://youtu.be/PWfQtFzGSXI?si=uCEn6gtxRhUdmGYA) | [Watch Video 2](https://youtu.be/3u0i-vdD0mg?si=nGTwAJwP9PzI-ekj).

One of the highlights is how you can view JSON as an easy-to-read grid. Xplorer is a great way to show-off what your APIs can do to business users. You can also view payloads as raw-text, with syntax-coloring. 

Both `Request` and `Response` are shown side by side for convenience. You can add user-friendly labels to each API call for even better readability. Scripting support allows you to scale from simple hard-coded requests to dynamic URLs, headers and payloads and un-limited "chained" calls.

The application runs locally - which means that all your data is secure, you can test APIs that run on `localhost` or within your network, and you won't be blocked by [CORS restrictions](https://stackoverflow.com/a/10892392/143475).

And with a [built-in MCP server](https://github.com/karatelabs/xplorer/wiki/MCP), you can use your LLM or IDE of choice to make calling APIs even easier than before.

**Here is a summary of features:**

<table>
<tr>

<td>

* Call HTTP APIs without writing code
* View responses in user-friendly tabular form
* Quickly edit and re-try calls
* Save calls to share or re-play later
* Dynamically chain multiple calls
* Switch between environments
* Validate expected API behavior
* Organize API flows in folders
* Document API workflows
* Save all data locally
* Easily install and run locally
* Call APIs on local-host or within your firewall
* Unlock your OpenAPI or Swagger specifications
* Use as an MCP server and let AI do the work

</td>
<td>

> [!NOTE] 
> For a detailed feature list and roadmap, <br/>refer to this page: [Features](https://github.com/karatelabs/xplorer/wiki/Features)

</td>
</tr>
</table>

# Installing
Download the latest installer file corresponding to your OS from the [Releases Page](https://github.com/karatelabs/xplorer/releases).

| Windows | Mac M1 - M4     | Mac Intel      | Linux (Debian) |
| ------- | --------------- | -------------- | -------------- |
| *.msi   | aarch64 / *.dmg | x86_64 / *.dmg | *.deb          |

If you face issues or if you want us to add support for another OS, please [raise open a ticket](https://github.com/karatelabs/xplorer/issues) or [contact us](https://www.karatelabs.io/contact-us).

# Demo Samples

Use the [Help > Samples] menu to choose from a set of built-in samples that show you the power of Xplorer.

# Simple Requests

Click on `Run All` (to run all requests) or the :arrow_forward: button to step through the calls one at a time. You can set the URL, Path and HTTP Method. The body can be edited as plain-text, and there is syntax support for JSON.

<img height="400" alt="image" src="https://github.com/user-attachments/assets/e3069f30-1ebe-45f9-aee3-8416580dbfc0">

<div>&nbsp;</div>

If you want the URL to be set "globally" you can do this via a global [Config Variable](#global-variables). Use the [Options > Show Configuration] menu to open the right panel and view or edit the environment variables.

# Chaining

Chaining can be done by directly referring to specific parts of the previous response. This can be done using expressions in this form: `${response.body.someName}`.

For example, here we use a value from the previous response as a path parameter. The placeholder-substitution system uses the "dollar" and "curly braces" convention, for example: `${foo}`

<img height="250" alt="image" src="https://github.com/user-attachments/assets/b254c19b-a362-4f60-8a5f-0629c3965b92">

# Placeholders

Placeholder substitution is supported for all the following:

URL | Path | Body | Headers | Params

Examples of how you can dynamically set headers are shown below:

<img height="300" alt="image" src="https://github.com/user-attachments/assets/8192a1ea-dd51-40da-873b-4c0085e502e6">

<div>&nbsp;</div>

Header manipulation is essential for getting past many authorization schemes.

Here below are examples of how to shape query parameters:

<img height="300" alt="image" src="https://github.com/user-attachments/assets/7e28f343-e11f-4ebb-84bc-bb4a787970fe">

# Advanced Scripting

You can "save" data that persists for the whole sequence. This is commonly needed to perform CRUD via REST-ful HTTP calls.

For example you can use the `After` section to evaluate expressions. These are small snippets of simple JavaScript. Here we save `id` and `booking` for future reference. Note that the `booking` comes from the `request` ! This avoids the need for extensive cut-and-paste and can save you a lot of time.

<img height="250" alt="image" src="https://github.com/user-attachments/assets/3ff7d3b7-4d67-44e0-b3e3-1665991130d5">

The `Before` and `After` "action" phase can also be used to [configure key behavior](#global-variables) of the HTTP client. A very common need is to set all (future) headers to include an `Authorization` token. Here is one way to do it where we grab a property called `access_token` out of the response.

> Values entered in `Before` and `After` expressions are pure JS expressions and don't need round-brackets or placeholders.

The next line then sets up all future headers to include `{ Authorization: 'Bearer ' + token }` which is a simple JavaScript expression with string-concatenation.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/cd7536aa-542d-46ea-a5a6-8048ec92f8ca" />

Use the action type `Set Config` for the behavior settings. Make sure you hit `Save` after any changes.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/6658ba60-afc3-4d34-993a-1f546a4ae6e9" />

# Built In Functions

A set of built-in functions are designed for common needs such as generating UUIDs or for date and time manipulations.

You can find a reference guide here: [Built In Functions](https://github.com/karatelabs/xplorer/wiki/Built-In-Functions).

# JSON Manipulation

Here we are updating JSON by evaluating an expression. We change one value within the `booking` payload in the `Before` section.

<img height="250" alt="image" src="https://github.com/user-attachments/assets/7f56d3b5-2f10-4867-9495-baedec4149ed">

# JSON Re-Use

Karate Xplorer has a short-cut to insert a variable into a payload or anywhere expressions are supported. 
* If an expression is enclosed in round-brackets, it will be converted to JSON at run-time.
* The expression has to begin and end with round-brackets

This is most commonly used to set the `Request`:`Body`.

See how easy it is to re-use a variable that happens to be JSON. Look at the `Body` below set to `(booking)`.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/b0322d7d-49e3-4ee3-8088-fa42e781bca9">

# Embedded Expressions

You can dynamically change JSON payloads using Karate-style [JSON templating](https://github.com/karatelabs/karate#embedded-expressions) via variable substitution - for e.g. `{ foo: '#(bar)' }`.

Here is an example of changing the `totalPrice` using the `bookingPrice` variable:

<img height="350" alt="image" src="https://github.com/user-attachments/assets/daa6406a-2c4e-4ff7-ba6f-1ef4055c82ae">

# Global Variables

You can add multiple variables that will be initialized at the start of a run. The term `xp.url` is a "special" [config variable](https://github.com/karatelabs/xplorer/wiki/Config-Variables) that will be used as a "default" if no URL is provided for an individual call. 

You can mix and match for convenience. For example you can change the URL for one single request, experiment with it and then change it back (or have it empty). You can also have `xp.url` defined as an [Environment Variable](#environment-switching) as shown in the next example.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/dd332d2d-1bf0-4091-bc3c-62da688ce229" />

<div>&nbsp;</div>

The example below shows how we can also set the data-type. Here, `bookingPrice` is expressed as a number by using round-brackets. You do the same for boolean values.

<img height="350" alt="image" src="https://github.com/user-attachments/assets/427d783f-9e78-4767-9125-b39b0e934a75" />

And in the rare case where you want to set a value to null, use: `(null)`.

# JS Functions

[Variables](#global-variables) or anything set up dynamically using [`Before` and `After` actions](#advanced-scripting) can be any kind of JavaScript variable. That means strings, numbers, booleans, JS Objects, JS Arrays and even JS functions. Even the arrow notation is supported, which can keep concise the setting up of sophisticated dynamic behavior.
 
# Environment Switching

You can manage all environments in one view.

<img height="350" alt="image" src="https://github.com/user-attachments/assets/c0b89a26-e95e-4380-b00b-53c4a9ff8d48" />

<div>&nbsp;</div>

Switching then becomes a matter of using the drop-down in the top menu-bar.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/d239fd25-3c3d-4cc2-9dff-2738e30bca9b">

# Saving Files

The [File > Save] menu gives you the option to save the sequence currently being edited to your local-drive.

Karate Xplorer sequence files have to have the **`.kxp`** extension.

# Folder View

You can open a folder that acts as a local "workspace" by clicking on the `Folder View` button on the extreme left and then opening a folder from the file-system.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/05c14bca-662f-4ff1-a03b-b57458032c8f">

Once open, it is very easy for you to switch between different `*.kxp` files by expanding folders if needed and clicking on them.

<img height="400" alt="image" src="https://github.com/user-attachments/assets/84354af2-1364-4d1d-92ec-71037a64044b" />

# Import

> [!NOTE]
> To be able to use or convert imported data in Xplorer requires a paid subscription.

This is a tab in the right panel which can be opened via the menu [Options > Show Configuration]. Click on the [Open File] button to import any valid file.

<img height="600" alt="image" src="https://github.com/user-attachments/assets/04e3fb27-fab4-4c1e-a182-2b703fb2f170">

<div>&nbsp;</div>

Once imported you can click on each row-item of the API data imported and add it to your Xplorer sequence. You also have the option to directly export as a Karate test script without going through Xplorer. This is convenient for teams e.g. migrating from Postman or other HTTP clients. Watch the last part of this short video for a preview: [Xplorer Highlights](https://youtu.be/3u0i-vdD0mg?si=dtCA2eo9u8gdDVbJ).

Also see the detailed documentation for [OpenAPI and Swagger import](https://github.com/karatelabs/xplorer/wiki/OpenAPI).

# Export

You can use the `Export` tab to export the Xplorer sequence you are working on as a Karate test. This is a great way for business-users to hand off flows to the development team for formal test-automation in CI/CD. You can now get the capabilities of [HTML reports](https://github.com/karatelabs/karate#test-reports) and [performance testing](https://github.com/karatelabs/karate/tree/master/karate-gatling).

## Export cURL

Once a request has been made, you can use the options drop-down to copy the request as a cURL command. This is a convenient way to pass information to development teams or other tools.

<img height="250" alt="image" src="https://github.com/user-attachments/assets/6eda0375-c0a3-4b72-9282-a8153c5df692">

# Output HTML

You can re-format the response JSON (or any variable in scope) using a simple HTML templating system built-in to Xplorer. This is useful especially when dealing with JSON arrays. In fact there is an action specifically focused on rendering a JSON array into an HTML table.

See it in action below. Note how you can flatten a nested structure using path expressions if needed, see the use of `company.name` below.

<img height="400" alt="image" src="https://github.com/user-attachments/assets/9b3cd503-2472-46b9-9e41-4d59c559c00d" />

<div>&nbsp;</div>

Refer to the built-in demo samples, that even show rendering of images. For a quick intro to the templating system, refer [HTML Templating](https://github.com/karatelabs/xplorer/wiki/HTML-Templating). Also refer to this video of a practical use of the HTML Output system, making it easy for business users to understand a given system via APIs without having to depend on developers: [Insurance Domain Example](https://youtu.be/z-R61gex3TE?si=rs5sqOK_8eyUpm-c).

# MCP
You can use Xplorer as an MCP server. This allows you to create flows quickly using your LLM of choice while referring to requirements documentation, API specification or live HTTP endpoints. You can also tap into advanced features like spinning up a mock-server.

Refer to the [detailed documentation for MCP](https://github.com/karatelabs/xplorer/wiki/MCP).

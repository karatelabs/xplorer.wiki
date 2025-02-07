![Karate Xplorer GIF](https://github.com/karatelabs/xplorer/assets/915480/cd032498-dcca-48e0-8ad6-c6e62a1da46d)

Karate **Xplorer** makes calling HTTP APIs easy and fun - and you can chain multiple calls to tell a story. [Watch Video](https://youtu.be/53FFmxO_kOY?si=UZFOv6pe-0Q5dmr7)

One of the highlights is how you can view JSON as an easy-to-read grid. Karate Xplorer is a great way to show-off what your APIs can do to business users. You can also view payloads as raw-text, with syntax-coloring. 

Both `Request` and `Response` are shown side by side for convenience. You can add user-friendly labels to each API call for even better readability. Scripting support allows you to scale from simple hard-coded requests to dynamic URLs, headers and payloads and un-limited "chained" calls.

The application runs locally - which means that all your data is secure, you can test APIs that run on `localhost` or within your network, and you won't be blocked by [CORS restrictions](https://stackoverflow.com/a/10892392/143475).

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
* Document API workflows
* Save all data locally
* Easily install and run locally
* Call APIs on local-host or within your firewall

</td>
<td>

> [!NOTE] 
> For a detailed feature list and roadmap, <br/>refer to this page: [Features](https://github.com/karatelabs/xplorer/wiki/Features)

</td>
</tr>
</table>

# Installing
Download the ZIP file corresponding to your OS from the latest from the [Releases Page](https://github.com/karatelabs/xplorer/releases).

| Windows      | Mac M1 - M4    | Mac Intel     | Linux         |
| ------------ | -------------- | ------------- | ------------- |
| win32-x86_64 | macosx-aarch64 | macosx-x86_64 | (contact us)  |

> [!NOTE]  
> A native installer is on the [roadmap](https://github.com/karatelabs/xplorer/wiki/Features#install). If you face issues or if you want us to add support for your OS, please [raise an ticket](https://github.com/karatelabs/xplorer/issues) or [contact us](https://www.karatelabs.io/contact-us).

Extract the ZIP into a directory of your choice. Then, depending on whether you are on Windows or Mac, follow the instructions below.

| Windows | Mac / Linux |
| ------- | ----------- |
| Directly click and open `start.bat` | Open a **Terminal** in the `karate-xplorer` folder and run **`./start`** |
| Windows may show a warning message, but accept the error and proceed | You can now close the Terminal without issues |
| The first time, it may take a minute for the window to appear, so be patient | | 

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

<img height="200" alt="image" src="https://github.com/user-attachments/assets/b254c19b-a362-4f60-8a5f-0629c3965b92">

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

<img height="300" alt="image" src="https://github.com/user-attachments/assets/3ff7d3b7-4d67-44e0-b3e3-1665991130d5">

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

You can add multiple variables that will be initialized at the start of a run. The `_url` is a "special" [config variable](https://github.com/karatelabs/xplorer/wiki/Config-Variables) that will be used as a "default" if no URL is provided for an individual call. 

You can mix and match for convenience. For example you can change the URL for one single request, experiment with it and then change it back (or have it empty). You can also have a `_url` defined as an [Environment Variable](#environment-switching).

<img height="400" alt="image" src="https://github.com/user-attachments/assets/f8822a32-4ff6-494b-ba7b-b99a66966cb0">

<div>&nbsp;</div>

Note how we also set the data-type of `bookingPrice` to a number by using round-brackets. You do the same for boolean values. 

And in the case where you want to set a value to null, use: `(null)`.

# JS Functions

Coming Soon
 
# Environment Switching

You can manage all environments in one view.

<img height="400" alt="image" src="https://github.com/karatelabs/xplorer/assets/915480/d773ef67-5258-4eb6-9e9a-60a6dc39ed9b">

<div>&nbsp;</div>

Switching then becomes a matter of using the drop-down in the top menu-bar.

<img height="300" alt="image" src="https://github.com/karatelabs/xplorer/assets/915480/71d7b71b-6f2b-4b7c-a83c-9216cc1a1ae9">

# Saving Files

The "Save" menu gives you the option to save the sequence currently being edited to your local-drive.

Karate Xplorer sequence files have to have the **`.kxp`** extension.

<img height="400" alt="image" src="https://github.com/karatelabs/xplorer/assets/915480/5e4e7d36-1cf4-4b15-abae-a38f362ce6bb">

# Import

Click the `[...]` button on a step to bring up the "Import" option. 

<img height="400" alt="image" src="https://github.com/karatelabs/xplorer/assets/915480/35f73e06-22af-4b95-966c-54da07716ed8">

<div>&nbsp;</div>

Then paste your API data into the text-field and click Submit.

<img height="350" alt="image" src="https://github.com/karatelabs/xplorer/assets/915480/1a805fc2-f797-4bbd-a9e6-a94dc010d028">

# Export

You can also convert Postman, OpenAPI, Swagger, cURL and HAR formats and export them to [Karate]() scripts in one step. Click `Open` and then the `Import` button. You can paste API data into the left text-area and click `Import` to see the Karate equivalent.

<img height="400" src="https://github.com/karatelabs/xplorer/assets/915480/ebfdcf8f-6101-4b5d-8fba-7423c02179f4">

<div>&nbsp;</div>

You also have the option to open the API data in Xplorer itself and make requests.
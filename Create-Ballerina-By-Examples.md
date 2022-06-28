## Overview

This document demonstrates how to add a BBE and write its content using markdown syntax.

## Select the branch to send the BBE update

The BBE sources can be found in the `<ballerina-distribution-repo>/examples/` directory. You can select the branch to update the BBEs as follows.

- `master` branch - BBE updates that should immediately be reflected in the live site
- respective update release branch (e.g., `release-2201.2.0`) - BBE updates of the next update release
- `2201.0.x` branch - BBE updates of the next patch release

## Create the directory structure of a BBE

Below is the directory structure of a BBE directory (in the `ballerina-distribution` repo) in a `tree format`.

>**Note:** A maximum character limit of 100 applies to all BAL files of the BBEs. Also, you can remove the extra line breaks added in the code comments of the BAL files that were used to render the RHS comments correctly in the previous design.

> /examples
>
> |--- bbe-url
>
> |&nbsp;&nbsp;&nbsp;&nbsp;|--- bal_file(s)
>
> |&nbsp;&nbsp;&nbsp;&nbsp;|--- out_file(s)
>
> |&nbsp;&nbsp;&nbsp;&nbsp;|--- metatags_file
>
> |&nbsp;&nbsp;&nbsp;&nbsp;|--- **md_file**


The above files can be described as follows.

    - `.bal` - sample code to display on the Ballerina website.
    - `.md` - sample content displayed in each example on the Ballerina website. The name should be the same as the name of the directory with hyphens replaced by underscores.
    - `.out` - output of the sample displayed at the bottom inside a black colour box on the Ballerina website. The output file for a particular `.bal` file should have the same name as the `.bal` file but with the `.out` extension.
    - `_test.bal` - Contains the test to validate the output of the BBE during the build time. 

        For example,

        <img src="https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/bbe-folder-structure.png" alt="BBE folder structure" width="250" height="150">
    - `.metatags` - Contains the meta description and keywords to build SEO in the webpage. The description should be 50-160 characters long, and there should be 3-5 keywords that are comma-separated.
    
        For example, see the  [Hello World BBE .metatags file](https://github.com/ballerina-platform/ballerina-distribution/blob/master/examples/hello-world/hello_world.metatags). 

>**Info:** You can add `.proto`,`.conf`, and `.toml` etc. files also to be displayed on the website. For example, see the [GRPC Bidirectional Streaming BBE](https://ballerina.io/learn/by-example/grpc-bidirectional-streaming.html).

## Create the markdown file

In the BBE folder (`./examples/<bbe-url>`), if a markdown file doesn’t exist, create a new markdown file with the name of the BBE.

> E.g., `hello_world.md`

### Write the BBE body content

- The content written in the markdown file will be rendered in the body of the BBE page. The page content will be created in the order the content is written in the markdown file.

- The content can include any markdown syntax. In the converting process, they will be converted into corresponding HTML tags.

- Apart from the basic markdown syntax, there are **2** special syntax for `ballerina code snippets` and `ballerina outputs` of a BBE.

<table>
    <tr>
        <th>Component</th>
        <th>Syntax</th>
    </tr>
    <tr>
        <td>Ballerina Code</td>
        <td><i>::: code &lt;resource_file_name&gt; :::</i></td>
    </tr>
    <tr>
        <td>Output</td>
        <td><i>::: out &lt;resource_file_name&gt; :::</i></td>
    </tr>
</table>

> E.g.,
>
> 1.  **_::: code hello_world.bal :::_**
> 2.  **_::: out hello_world.out :::_**

### Sample markdown file content

![BBE_md_sample](https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/bbe-md-sample.png)

## Generate the HTML BBE pages from the markdown files

The `markdownConverter.js` script located at `<ballerina-dev-website-repo>/.github/scripts/bbe` is used to generate the HTML BBE pages using the markdown files.

For more details on the markdown converter script, see [Ballerina By Example generation script](https://github.com/ballerina-platform/ballerina-dev-website/wiki/Ballerina-By-Example-generation-script).
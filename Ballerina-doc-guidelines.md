- [Ballerina By Examples guidelines](#ballerina-by-examples-guidelines)
- [Ballerina API documentation guidelines](#ballerina-api-documentation-guidelines)

Below is a list of guidelines that must be followed when updating and adding new BBEs and API Docs.

## Ballerina By Examples guidelines

1. Make the BBEs small, simple, and straightforward. Do not create examples with large lines of code. Otherwise, it will require scrolling through a large example to understand the use case. 

2. Create realistic examples whenever possible. Make sure the example, which explains some features shows a practical scenario when it can be used. However, sometimes, it may not be possible to create a small-enough practical scenario. It will be required to use your judgment to decide that. 

3. Each new BBE should have its own directory named after it. The directory name should be in all lowercase letters. Use hyphens (`-`) in the directory names (e.g., `hello-world`) and underscores (`_`) in the file names (e.g., `hello_world.bal`).

>**Note:** All titles should be in sentence case (i.e., only the first letter of the title should be in uppercase).

4. If a new example is added/deleted, update the `index.json` file as well.

    >**Info:** Individual BBEs can be configured to disable the playground link generation and to override the default GitHub edit URL by setting the `disablePlayground` and `githubLink` properties accordignly in the `index.json` file. 

    For example,

    ```json
    {
    	"title": "Ballerina Basics",
    	"column": 0,
    	"category": "Language concepts",
    	"samples": [
        	{
            	"name": "Functions",
            	"url": "functions",
            	"githubLink": "https://github.com/ballerina-platform/ballerina-lang/tree/ballerina-1.2.x/examples/functions/",
            	"disablePlayground": true
        	}
    	]
    }
    ```

5. Each new example should contain at least the following files.

    - `.bal` - sample code to display on the Ballerina website.
    - `.md` - sample content displayed in each example on the Ballerina website. The name should be the same as the name of the directory with hyphens replaced by underscores.
    - `.out` - output of the sample displayed at the bottom inside a black colour box on the Ballerina website. The output file for a particular `.bal` file should have the same name as the `.bal` file but with the `.out` extension.
    - `_test.bal` - Contains the test to validate the output of the BBE during the build time. 

        For example,

        <img src="https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/bbe-folder-structure.png" alt="BBE folder structure" width="250" height="150">
    - `.metatags` - Contains the meta description and keywords to build SEO in the webpage. The description should be 50-160 characters long, and there should be 3-5 keywords that are comma-separated.
    
        For example,
        
        [Hello World BBE .metatags file](https://github.com/ballerina-platform/ballerina-distribution/blob/master/examples/hello-world/hello_world.metatags)  
        description: BBE on how to print “Hello, World!” using a main function in Ballerina. A public function named main is considered as an entry point to a Ballerina program.  
        keywords: ballerina, ballerina by example, bbe, hello world main function
        

6. Write the `.description` file content in general markdown syntax.

7. As a best practice, add the `bal` command and the corresponding output as a common pattern in the `.out` files.

    For an example with main:

    ```bash
    $ bal grpc --input grpc_bidirectional_streaming.proto  --output stubs
    Successfully extracted the library files.
    Successfully generated the Ballerina file.
    ```

8. Service examples demonstrating client-server scenarios have a `.bal` file only for the server and two different output files. That is, one to display the server output (`.server.out` file) and the other (`.client.out` file) to display the cURL command and the output. These two separate output files can be introduced with `.server` and `.client` suffixed to the file names. 

    For example, see the  `hello_world_service.server.out` and `hello_world_service.client.out` files below of the [Hello World Service BBE](https://github.com/ballerina-platform/ballerina-distribution/tree/master/examples/hello-world-service).

    <img src="https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/service-examples.png" alt="A service example" width="250" height="150">

    >**Note:** The `server.out` file will be displayed first on the website.
    
9. Unless it is really required, it is not encouraged to have multiple BAL files in the same sample. In that case, each BAL file can have its own name and the `.out` file should match the name of the `.bal` file. For example,

    <img src="https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/mulitple-bal-files.png" alt="A service example" width="350" height="150">

    >**Note:** The `publisher.bal` file and its `publisher.out` file will be displayed first on the website (before the subscriber files).

10. You can add `.proto`,`.conf`, and `.toml` files also to be displayed on the website. For example, see the [GRPC Bidirectional Streaming BBE](https://ballerina.io/learn/by-example/grpc-bidirectional-streaming.html).

>**Note:** The `.proto` files will be displayed first on the website. The `.conf` and `.toml` files will be displayed just before the last `.out` file.

11. Use language features to make the examples look elegant (and small). For example, string templates, functional iteration, anonymous functions, etc.

12. Use meaningful variable names, function names, etc.

13. Remove unused imports in `.bal` files.

14. Format the Ballerina source using an IDE Plugin. 

15. Do not set (too many or any) optional properties in BBEs (e.g., JDBC connection pooling props). Users will figure it out with code assistance or with additional documentation as those will be covered in the User Guide. Also, all the possible options will be covered in the API docs.

16. All keywords and any other word, which needs to be highlighted should be used with backquotes (e.g.,  `xml`).  Do not use a single quote as it will not get highlighted on the Ballerina website. 

    For example, if the keywords are added with backquotes in the BAL file of the BBE as follows,

    ![Code comment in BAL file](https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/bal-file-comment.png)

    will get highlighted in the Ballerina website as follows.

    ![Comment in the BBE](https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/bbe-comment.png)

17. Simplify error handling. Use `check` whenever possible. These examples do not need to show all possible error-handling situations. These possibilities can be shown in the actual error-handling BBEs.

18. As a practice, use `ballerina/io` methods in main examples and `ballerina/log` methods in the examples with services. Do not use both `io:println` and `log:printInfo` in the same sample.

19. Keep the length of the code lines in BBEs to a maximum character count of 100 per line in BAL files. Else, they get wrapped and you get horizontal scroll bars in the code view in the website reducing the readability.

    <img src="https://github.com/ballerina-platform/ballerina-dev-website/blob/master/img/max-char-count.png" alt="Max character count" width="520" height="70">

20. Add comments in the BAL files as much as possible with “//” as they are used as a mechanism to describe the code.

21. The comments should be valid sentences (i.e. start with an upper case letter and end with a full stop etc.), and try to keep the code-level comments short. 
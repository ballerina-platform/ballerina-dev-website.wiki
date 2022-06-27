## Inputs and outputs

<table>
    <tr>
        <td><b>Inputs</b></td>
        <td>Latest examples directory from ballerina-distribution [<a href="https://github.com/ballerina-platform/ballerina-distribution">1</a>] repository.</td>
    </tr>
    <tr>
        <td><b>Outputs</b></td>
        <td>HTML files corresponding to the BBEs.</td>
    </tr>
</table>

## Process

### Prerequisites

Download and install Node.js [[2](https://nodejs.org/en/download/)].

### Install dependencies

>**Note:** The scripts can be found in the [`bbe-generation-v2` branch](https://github.com/ballerina-platform/ballerina-dev-website/tree/bbe-generation-v2/.github/scripts/bbe).

1. Navigate to the directory, which includes the script.

```bash
cd ./.github/scripts/bbe
```

2. Install the dependencies.
  
```bash
npm install
```

3. navigate back to the root of the repo

```bash
cd ../../..

```
### Delete the existing BBE HTML files

You can either;

1. Delete all the HTML files located in the `./learn/by-examples` directory excluding the `404.html` and `index.html` files by executing the command below.

```bash
find ./learn/by-example -type f \( -name "*.html" ! -name "404.html" ! -name "index.html" \) -delete
```

### 4. Running the script

- The script `markdownConverter.js` is used to convert the BBE content written in markdown to HTML.

<table>
    <tr>
        <td><b>Location from root</b></td>
        <td>./.github/scripts/bbe/markdownConverter.js</td>
    </tr>
    <tr>
        <td><b>Inputs</b></td>
        <td>
            1. Location of the <b>examples</b> directory.</br>
            2. Location of the output to be saved.
        </td>
    </tr>
    <tr>
        <td><b>Outputs</b></td>
        <td>HTML files corresponding to the markdown BBE files.</td>
    </tr>
</table>

- From the root of the ballerina-dev-website repository, run the script using Node.js.

```bash
node ./.github/scripts/bbe/markdownConverter.js <relative_path_to_examples> <relative_path_for_output_HTMLs>
```

> By default,
>
>1. <relative_path_to_examples> = “./examples”
>2. <relative_path_for_output_HTMLs> = “./learn/by-example”

- Generated output BBE HTML files will be saved in the specified directory.
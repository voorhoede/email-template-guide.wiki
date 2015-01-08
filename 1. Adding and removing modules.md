#Components and Views
Our email_guide is based on working with components and views. Components are little parts of code like a header or footer section. In the views you can combine these components to generate a complete template. Components and views are both modules. You can create or remove modules using a prompt.

## Creating a module

`$ npm run add-module`

It will ask you:
- If you want to create a `component` or a `view`
- What you want the name of the module to be
- Which types of files you want the module to contain (by hitting space you can select or deselect a file type)

**Executing this command will:**

- Create a new directory with the given name in the components or views directory
Copy the chosen types of files from the `_template` directory into the newly created directory.
- Rename the copied files to match the module name (with the exception of README.md)
Fill placeholder inside the copied files with the designated module type and name.
- Entering the name of a module that already exists, will add files you choose to the files that are already in the module. No files will be overridden.

## Removing a module
To remove a module you simple run the following command:

`$ npm run remove-module`
1. Create a Snowpack React project. You can use TypeScript if you want
2. Add a **antares.manifest.json** to your /public directory with the following content
```
{
  packageName: string; // Unique identifier, use reverse domain name notation
  name: string; // Global name for the plug-in
  desc: string; // Plug-in description written in markdown
  permissions: AntaresPermission[]; // Required permissions to install
  icon?: string; // Icon URL, should be 1:1, SVG prefered
  dependencies?: string[]; // Array of other plug-ins package names required for this plug-in to load
}
```
3. Add your required permissions
```
{
  Email = 'antares:user:email', // Get user's email
  FullName = 'antares:user:full-name', // Get user's full name
  CreateTables = 'antares:meta:tables:create', // Create fully custom tables
  WriteSimpleJSON = 'antares:meta:simple-json:write', // Write simple JSON (see simple-json docs)
  PluginList = 'antares:meta:plugins:list-all', // Get all other plugins
}
```
4. Create your entry point at `src/antares.plugin.tsx` the default export should be a React component. This is the file that Antares will look for and then attempt to load it
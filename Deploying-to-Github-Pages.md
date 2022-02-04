To deploy a Nextjs codebase to Github pages there is a lot of workaround needed to be followed. 
1. Create a GitHub action file. 
2. In the code base add `next.config.js` and add
   ```
   const basePath = `/${require('./package.json').name}`;
   module.exports = {
     basePath: basePath,
     assetPrefix: basePath
   }
   ```
3. Use all the asset files such as images from a subfolder in the public directory, in case of this repo `./images` is used.
4. Since Github pages don't support `_` underscore named folders, create a `.nojekyll` file in public folder.
5. And that is it. Push the code and it would be deployed to Github Pages.
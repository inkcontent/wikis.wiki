We've started using Github Packages (GP) to publish our own modules as private NPM packages. Some of the exiting packages will also be moved to GP. This wiki is intended to help you with publishing packages and installation.


#### Basics

Any repo in our org can be published as a module on NPM. The visibility of the module, public or private, will depend on the visibility of the repo. i.e: if the repo is private, the module will also be private by default and only accessible to users with org's (stacktools) access.


#### Auth

You'll need to be logged in to NPM CLI using your Github credentials to either install or publish a repo as a package.

Here's how to do that:

```
npm login --registry=https://npm.pkg.github.com
> Username: USERNAME
> Password: TOKEN
> Email: PUBLIC-EMAIL-ADDRESS
```

Here the USERNAME and the PUBLIC-EMAIL-ADDRESS are the ones used in INK's GitHub account. For Password, generate a personal token [from here](https://github.com/settings/tokens) with at least `write:packages` scope. **DO NOT** use your Github's password here.


#### Installation

To be able to install these packages, you'll need to have a `.npmrc` file in the root of your project with the following content (along with anything else you may need in it):

```
@stacktools:registry=https://npm.pkg.github.com
@inkcontent:registry=https://npm.pkg.github.com
```


#### Publishing

WIP

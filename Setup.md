This is a guide for setting up a development environment for Omnichat.

First, `cd` into a directory where you would like to keep the project. Next, clone the repo with:
```
git clone https://github.com/ApexDevelopment/Omnichat
cd Omnichat
```

Then, install NPM dependencies:
```
npm install
```

This will pull down the Omni server from https://github.com/ApexDevelopment/Omni. The preferred editor for working on Omnichat (and Omni) is VS Code. Open VS Code in the current directory:
```
code .
```

Any time you are working on Omnichat, **ensure you have the latest version of Omni** by running:
```
npm update omni
```

As a rule of thumb, if you are working on a new feature, making an API change, or doing a large refactoring, you should create a new branch, do your work on that branch, and then merge the changes when you are done. Create a new branch with:
```
git checkout -b my-branch-name
```

To launch the Omnichat website locally so you can test your changes, run:
```
npm run start-dev
```

By default, this will start the webserver at `localhost:80`. When you're done making changes, merge your changes by switching back to `main` and using `git merge`:
```
git checkout main
git merge my-branch-name
```

If you are making a small bug fix or change, you do not have to create a new branch, you may work directly on `main`.

You can also do all of these steps using VS Code's very good built-in source control. See [this article from Microsoft](https://code.visualstudio.com/docs/sourcecontrol/overview), which includes details about how to resolve merge conflicts.
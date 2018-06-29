To install the IMA.js application development stack, start by cloning this git
repository:

```console
git clone https://github.com/seznam/IMA.js-skeleton.git
```

Switch to the cloned `IMA.js-skeleton` directory and run the following commands
to set-up your application:

```console
npm install
npm run app:hello
npm run dev

// for older browser (IE11)
npm run dev --legacy-compat-mode
```

These commands install the dependencies locally, prepare the basic demo
application and start the development server. Go ahead and open
[`http://localhost:3001/`](http://localhost:3001/) in your browser!

Running `npm run dev` builds ES6 version of your app. Transpiling to ES5 happens only when you append `--legacy-compat-mode` flag or when running `npm run build` command *(see [Production use](#production-use))*.

You also may want to install the [`gulp`](http://gulpjs.com/) tool globally in
order to access all the available tools, examples and commands (you may need to
use `sudo` on a UNIX-like system):

```console
npm install -g gulp
```

You probably will have to install also [`node-gyp`](https://github.com/nodejs/node-gyp#installation) - follow the installation instructions for your operating system in the linked README.md.

You may also try other local demos by running either of the following commands:

`npm run app:feed` - [Demo](https://imajs.io/examples/feed) - [Source code](https://github.com/seznam/IMA.js-examples/tree/master/feed)

`npm run app:todos` - [Demo](https://imajs.io/examples/todos) - [Source code](https://github.com/seznam/IMA.js-examples/tree/master/todos)

## Production use

If you want to deploy your IMA.js application to production, the installation is
similar to the dev enviroment.

To install the IMA.js application, start by cloning your application git
repository on your production server:

```console
git clone https://github.com/seznam/IMA.js-skeleton.git // use your application's repository
```

Switch to the cloned directory and run the following commands to set-up your
application - same as in the development mode:

```console
npm install
npm run build
```

Now your server is ready for running the built IMA.js application.

You can run your application using the following command:

```console
npm run start
```

Your application is now running at [`http://localhost:3001/`](http://localhost:3001/)
(unless configured otherwise).

### Building for SPA deployment

It is also possible to deploy your IMA.js application as an SPA (single-page
application). To do that, run the following command to build your application:

```console
npm run build:spa
```

Your built application will be in the `build` directory, ready for deployment
to an HTTP server.
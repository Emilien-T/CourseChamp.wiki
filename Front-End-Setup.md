## Spring 

The framework chosen for this project was Spring. In order to initialize it, we used the website https://start.spring.io/. We decided to use Gradle as a build tool, and added dependencies for web, data-jpa, and postgresql.
After generating the .zip file from the website, we obtained the initial hierarchy of the project, which is as follows:

```
.
├── build.gradle
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew
├── gradlew.bat
├── settings.gradle
└── src
    ├── main
    │   ├── java
    │   │   └── ca
    │   │       └── mcgill
    │   │           └── ecse428
    │   │               └── CourseChamp
    │   │                   ├── CourseChampApplication.java
    │   │                   └── model
    │   │                       ├── Account.java
    │   │                       ├── Admin.java
    │   │                       ├── Course.java
    │   │                       ├── CourseOffering.java
    │   │                       ├── Professor.java
    │   │                       ├── Review.java
    │   │                       ├── Student.java
    │   │                       ├── Tag.java
    │   │                       ├── Vote.java
    │   │                       └── model.ump
    │   └── resources
    │       └── application.properties
    └── test
        └── java
            └── ca
                └── mcgill
                    └── ecse428
                        └── CourseChamp
                            └── CourseChampApplicationTests.java 
```

## Vue.js

For this project, we have opted for Vue.js as a tool to build the user interface, because we all had some experience with it.

### Initial setup 

In order to use Vue.js, we first must ensure npm and node.js are successfully installed by running the following commands:

```
$ node -v
v10.21.0 (or higher)
$ npm -v
6.14.4 (or higher)
```

We then install the CLI for Vue and the init add-on using the following commands:
```
npm install -g @vue/cli
npm install -g @vue/cli-init
```

To initialize the project, we ran the command ```vue init bootstrap-vue/webpack```

### Build Setup

**install dependencies**
npm install

**serve with hot reload at localhost:8080** <br/>
npm run dev

**build for production with minification** <br/>
npm run build

**build for production and view the bundle analyzer report** <br/>
npm run build --report

**run unit tests** <br/>
npm run unit

**run e2e tests** <br/>
npm run e2e

**run all tests** <br/>
npm test



The generated hierarchy is as follows:
```
.
├── README.md
├── build
│   ├── build.js
│   ├── check-versions.js
│   ├── dev-client.js
│   ├── dev-server.js
│   ├── utils.js
│   ├── vue-loader.conf.js
│   ├── webpack.base.conf.js
│   ├── webpack.dev.conf.js
│   ├── webpack.prod.conf.js
│   └── webpack.test.conf.js
├── config
│   ├── dev.env.js
│   ├── index.js
│   ├── prod.env.js
│   └── test.env.js
├── index.html
├── package-lock.json
├── package.json
├── src
│   ├── App.vue
│   ├── assets
│   │   └── logo.png
│   ├── components
│   │   └── Hello.vue
│   ├── main.js
│   └── router
│       └── index.js
├── static
└── test
    ├── e2e
    │   ├── custom-assertions
    │   │   └── elementCount.js
    │   ├── nightwatch.conf.js
    │   ├── runner.js
    │   └── specs
    │       └── test.js
    └── unit
        ├── index.js
        ├── karma.conf.js
        └── specs
            └── Hello.spec.js
```
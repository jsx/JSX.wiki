As of commit 1f05ca8 (Jun 26 2012), JSX has a built-in profiler.  An example of the profiler output can be found [here](http://kazuhooku.com/~kazuho/jsx.profiler.20120626/web/profiler.html?20120626010422).

Follow the steps below to use the feature.

## 1. add code that uploads the profile

The code would typically look like:

    if (JSX.profilerIsRunning()) {
        dom.window.setTimeout(function () : void {
            JSX.postProfileResults("http://localhost:5000/post-profile");
        }, 10000);
    }

The code will post the gathered profile after 10 seconds (10,000 milliseconds) to the profile server running at localhost:5000.

## 2. compile the code with --profile option

    % jsx --profile --release myapp.jsx

## 3. run the profile server

    % make server PORT=5000

## 4. run your application

When JSX.postProfileResult() succeeds, you will find a line like below in the console.

    Open http://localhost:5000/web/profiler.html?20120626010422

## 5. Open the URL

Open the URL specified in the console, and you will find the profile.
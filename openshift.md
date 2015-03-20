Making code changes
Install the Git client for your operating system, and from your command line run

    git clone ssh://550b5f91e0b8cdbe91000096@nettydemo-http2.rhcloud.com/~/git/nettydemo.git/
    cd nettydemo/

This will create a folder with the source code of your application. After making a change, add, commit, and push your changes.

    git add .
    git commit -m 'My changes'
    git push

When you push changes the OpenShift server will report back its status on deploying your code. The server will run any of your configured deploy hooks and then restart the application.

----
http://www.tearsofaunicorn.com/articles/2013/11/24/deploying-dropwizard-to-openshift.html
Install `awscli` and `awsebcli`.


    brew install awscli && brew install awsebcli

Run `eb init` and hit enter for everything (accept all the defaults) EXCEPT make sure that the region is us-east-1 and the application is `physicsisbeautiful`.

Edit `~/.aws/credentials` and add your security credentials in this format.

    [profilename]
    aws_access_key_id=XXXXXXX
    aws_secret_access_key=XXXXXXX

Run the following in the project directory to switch into `pib-prod`.

    eb use pib-prod --region us-east-1 --profile profilename

Deploy.

    eb deploy
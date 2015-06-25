The minimum permissions required by Dyn53 to operate is given in the following IAM policy document:

    {
        "Version": "2012-10-17",
        "Statement": {
            "Effect": "Allow",
            "Action": "route53:ChangeResourceRecordSets",
            "Resource": "arn:aws:route53:::hostedzone/HZEXAMPLE"
        }
    }

Note that `HZEXAMPLE` is a placeholder for the hosted zone ID that Dyn53 is to update.
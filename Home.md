1) Please create the new bucker with location at the East Cost of US. EU locations does not support required crypto algoritms and I decided not to spend time researching this issue.
2) Add following code to bucket's policy: 
`{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::016718985502:user/rc_audio_user2"
            },
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation",
                "s3:ListBucketMultipartUploads",
                "s3:PutObject"
            ],
            "Resource": [
                "arn:aws:s3:::rc-audio.test2",
                "arn:aws:s3:::rc-audio.test2/*"
            ]
        }
    ]
}`
where **016718985502:user/rc_audio_user2** is IAM user prefixed name and **rc-audio.test2** is bucket name.
3) Add following parameters to app.config:
`<add key="bucket" value="[bucket]/[directory1]/[directory2]" />`
`<add key="accessKey" value="***" />`
`<add key="secretKey" value="***" />`


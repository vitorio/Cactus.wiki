# Using your own domain

1. Make sure your bucket has the same name as your full domain name including www eg: www.mydomain.com
2. With your DNS provider, create a CNAME record that points to the full s3 url
    `CNAME www.mydomain.com -> www.mydomain.com.s3-website-us-east-1.amazonaws.com`


# Naked domains
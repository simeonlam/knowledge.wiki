### replace ip address in curl
curl https://DOMAIN.EXAMPLE --resolve 'DOMAIN.EXAMPLE:443:192.0.2.17'


# skip ssl check 
-k / --insecure
https://www.cyberciti.biz/faq/how-to-curl-ignore-ssl-certificate-warnings-command-option/
curl -k https://google.com
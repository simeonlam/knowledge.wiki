gitlab cmd
```
gitlab-ctl reconfigure
gitlab-ctl status

gitlab-ctl tail

gitlab-rails console

	Notify.test_email('simeon@simeon.com', 'Test mail from gitlab', 'This email is send from gitlab console for testing').deliver_now

Send-MailMessage -From 'simeon@simeon.com <simeon@simeon.com>' -To 'simeon@simeon.com <simeon@simeon.com>' -Subject 'Test mail' -SMTPServer 'smtp server'
```

### gitlab cache problem
```
Admin -> CI/CD -> Continuous Integration and Deployment -> Default artifacts expiration => 30 day >>> 12h
ref: https://www.cnblogs.com/hahaha111122222/p/15207203.html
```
![image](https://user-images.githubusercontent.com/2637396/179880585-47b1e4a2-2cf7-46b3-87d6-87e066d3b753.png)


### gitalb approval
https://about.gitlab.com/blog/2020/02/20/protecting-manual-jobs/
```
/etc/gitlab/gitlab.rb
## Latest options listed at https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/files/gitlab-config-template/gitlab.rb.template

## Url on which GitLab will be reachable.
## For more details on configuring external_url see:
## https://gitlab.com/gitlab-org/omnibus-gitlab/blob/629def0a7a26e7c2326566f0758d4a27857b52a3/README.md#configuring-the-external-url-for-gitlab
external_url 'http://192.168.0.11'
```

external_url 부분을 새로운 주소로 변경하고 터미널에서 
```
gitlab-ctl reconfigure
```
 를 호출 해주도록 한다. 그리고 정상적으로 URL 주소가 변경 된 것을 확인하면 되겠다.
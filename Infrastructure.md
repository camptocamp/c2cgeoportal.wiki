Hosted on Openshift

- Application: https://geomapfish-demo-2-4.camptocamp.com/
- C2c tools: https://geomapfish-demo-2-4.camptocamp.com/c2c
- Jira: https://jira.camptocamp.com/secure/RapidBoard.jspa?rapidView=283
- Grafana: https://grafana.camptocamp.com/d/000000208/projects?orgId=17&refresh=1m&var-line=prod&var-project=All
- Requirements: https://docs.google.com/spreadsheets/d/1Z72TgIdxf646fQNLI0X-754OiND385WgScuUsUWUalY/edit?pref=2&pli=1#gid=1778754203
- Test book: https://docs.google.com/spreadsheets/d/1BaNvBK6veoTJT85hSl4i5sYcVGgk0qIKTYYClAanG0k/edit#gid=936604556
- Sentry: https://sentry.camptocamp.com/geo/geomapfish-demo/searches/111/
- Internal FAQ: https://confluence.camptocamp.com/confluence/pages/viewpage.action?pageId=17564794
- Confluence: https://confluence.camptocamp.com/confluence/pages/viewpage.action?spaceKey=GeoSupport&title=GeoMapfish
- OpenShift: https://openshift-ch-3.camptocamp.com/console/project/gs-gmf-demo/browse/pods
- Mutualized print: https://mutualized-print.paas-ch-3.camptocamp.com/logs/login?back=/logs/source/demo_geomapfish_24
- Kibana: https://sysadmins.logs.camptocamp.com/app/kibana#/discover/31b5a7e0-e408-11e8-894f-4bc043cbb056?_g=(refreshInterval:(pause:!t,value:0),time:(from:now-24h,mode:quick,to:now))&_a=(columns:!(kubernetes.labels.service,kubernetes.container.name,level_name,msg),filters:!(('$state':(store:appState),exists:(field:level_name),meta:(alias:!n,disabled:!f,index:'77fa2b20-e351-11e8-8ce3-4503517ece5c',key:level_name,negate:!f,type:exists,value:exists)),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'77fa2b20-e351-11e8-8ce3-4503517ece5c',key:kubernetes.labels.release,negate:!f,params:(query:prod-2-4,type:phrase),type:phrase,value:prod-2-4),query:(match:(kubernetes.labels.release:(query:prod-2-4,type:phrase))))),index:'77fa2b20-e351-11e8-8ce3-4503517ece5c',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',desc))
- Google API: https://console.cloud.google.com/google/maps-apis/apis/street-view-image-backend.googleapis.com/credentials?project=geomapfish-demo&duration=PT1H&pli=1
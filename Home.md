Welcome to the CodeBroker wiki!

使用 doucker ELK [docker-elk](https://github.com/deviantony/docker-elk)

修改配置logstash\pipeline\logstash.conf
`input { 
    tcp {
     port => 5602
      codec => json {
             charset => "UTF-8"
         }
     }
    gelf {
       port => 12201
   }
} ``
filter{
   json{
      source => "message"
      remove_field => [ "server", "server.fqdn", "timestamp" ]
   }
}

## Add your filters / logstash plugins configuration here

output {
	elasticsearch {
		hosts => "elasticsearch:9200"
		user => "elastic"
		password => "changeme"
	}
}
`

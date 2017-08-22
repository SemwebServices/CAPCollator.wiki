# List all indexes
http://demo.semweb.co/es/_cat/indices?v

# List Alerts
http://demo.semweb.co/es/alerts/_search?q=*

# List subscriptions
http://demo.semweb.co/es/alertssubscriptions/_search?q=*

# Alerts matching GB subscription::
http://demo.semweb.co/es/alerts/_search?q=AlertMetadata.MatchedSubscriptions:country-gb-lang-en
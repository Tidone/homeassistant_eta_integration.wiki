Here you can find some frequently asked questions.

# `Unkown error occured` in Step 1 when setting up or configuring the integration
This error most likely occurs because you are using a proxy (nginx, Cloudflare, ...) to connect to Home Assistant.\
This proxy aborts the connection when it takes too long to complete, which is the case when the integration is set up.

You have to take a look at how to increase the connection timeouts (`proxy_connect_timeout`, `proxy_send_timeout`, `proxy_read_timeout` and `send_timeout`) to a higher value, like 10 minutes.\
You can restore the default values after finishing setting up the integration.
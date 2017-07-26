# Preparing your server environment

1) Install Memcached
_Memcached is used to store as much data as possible into memory for quick loading of data and rendering of pages. It's also used so PHP and Node can easily share data between each other._

```brew install php56-memcached```

2) Gearman
Install the async job manager *Gearman* from [gearman.org](http://gearman.org)
```Find documentation at http://gearman.org/getting-started```



# Checklist for getting Mimoto to work in your project

- composer install in your project root
- composer install in the `vendor/mimoto/momkai`
- npm install in `vendor/mimoto/momkai`
- start `node src/userinterface/app/javascript/realtime.js` from `vendor/mimoto/momkai`

Start Gearman
- `gearmand -d`
- start data worker `curl http://your_domain_name/mimoto.cms/workers/data`
- start slack worker (if applicable) `curl http://your_domain_name/mimoto.cms/workers/slack`
- to kill gearman: find with `ps aux | grep gearmand` and `kill -9 <process-id>` from previous command
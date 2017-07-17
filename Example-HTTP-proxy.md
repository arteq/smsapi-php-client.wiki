## Connect via proxy server

In case you're running the code from behind a firewall you can route the requests via a HTTP proxy server (ex Squid). 

    $client = new Client( 'LOGIN' );
    $client->setPasswordHash( 'PASSWORD' );

    // use Curl via a proxy
    $proxy = new Curl('https://api.smsapi.pl');
    $proxy->setHttpProxy( 'proxy.localhost:8080' );

    $smsapi = new SmsFactory($proxy);
    $smsapi->setClient($client);
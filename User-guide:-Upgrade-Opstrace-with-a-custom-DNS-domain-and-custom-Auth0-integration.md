# User guide: Upgrade Opstrace with a custom DNS domain and custom Auth0 integration

This user guide explains what you need to do to set up Opstrace with a custom DNS.

## Auth0 set up

Follow this [guide](https://github.com/opstrace/opstrace/wiki/User-guide:-custom-Auth0-integration) to set up Auth0.

## AWS DNS set up

First, pick a subdomain name, for example, `instance.example.com`. This means your Opstrace instance will be available at https://instance.example.com/.

Create a hosted zone in AWS Route53 for the subdomain `instance.example.com`. Find the name-servers assigned to it. Add an NS record in the root domain (where you manage `example.com` DNS records) to route traffic to the subdomain.

### Additional information:

* https://aws.amazon.com/premiumsupport/knowledge-center/create-subdomain-route-53/
* https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-routing-traffic-for-subdomains.html

## Upgrade

Before upgrading, add `custom_dns_name`, `custom_auth0_client_id` and `custom_auth0_domain` to your Opstrace instance `config.yaml`, for example:
 
```
tenants:
  - default
cert_issuer: letsencrypt-prod

custom_dns_name: instance.example.com
custom_auth0_client_id: AUTH0_KEY_ID_HERE
custom_auth0_domain: AUTH0_DOMAIN_HERE
```

Download the latest release of the [Opstrace CLI](https://github.com/opstrace/opstrace/releases/tag/v2021.11.17) and run the upgrade command as usual:

```
./opstrace upgrade aws INITIAL_INSTANCE_NAME -c config.yaml
```

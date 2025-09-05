# Envoy Edge Config for Istio Gateway API

This repo contains configurations that can be applied to an OpenShift Cluster Ingress Operator Gateway API installation of OSSM/Istio, in order to implement some of [Envoy's edge proxy recommendations](https://www.envoyproxy.io/docs/envoy/latest/configuration/best_practices/edge.html).

- [**01-gatewayclass.yaml**](01-gatewayclass.yaml) - contains a basic GatewayClass definition with the correct controller name. Note that subsequent files reference this GatewayClass by name, so if it's changed here the references must be updated in other files as well.
- [**02-envoyfilter.yaml**](02-envoyfilter.yaml) - contains an EnvoyFilter that targets the above GatewayClass, and applies the following recommended edge proxy settings:
    - Listener per-connection buffer limit (bytes) = 32768
    - Cluster per-connection buffer limit (bytes) = 32768
    - HTTP Connection Manager (HCM) HTTP/2 max concurrent streams limit = 100
    - HCM HTTP/2 initial stream window size (bytes) = 65536
    - HCM HTTP/2 initial connection window size (bytes) = 1048576
    - HCM headers_with_underscores_action = REJECT_REQUEST
    - HCM merge_slashes = true
    - HCM request timeout = 300s
    - HCM request headers timeout = 60s
    - HCM max connection duration = 3600s
    - HCM max stream duration = 300s
    - Cluster max connection duration = 360s
    - Cluster max stream duration = 300s
    - Note, for timeouts specifically, Envoy is not prescriptive about the values that should be used, only that they are recommeded to be enabled. Values may be adjusted as needed.
- [**03-custombootstrap.yaml**](03-custombootstrap.yaml) - contains two ConfigMaps, which combined target the above GatewayClass and define/mount a custom Envoy bootstrap configuration into the Gateway pod(s). This applies the following recommended edge proxy settings:
    - Enable overload manager
        - shrink heap at 95% utilization
        - stop accepting requests at 98% utilization
        - Note, max heap size is set to 1 GiB in the custom bootstrap ConfigMap to correlate to Kubernetes memory limit for Gateway pods. Tune as necessary.

Once these have been applied to the cluster, Gateways can be created normally, using the `openshift-default` GatewayClass defined above. They will automatically have these custom settings applied by istiod.
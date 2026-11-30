{%- set _mod_docs_content_type = "PROCEDURE" %}
# Monitoring PTP fast event metrics {id="cnf-monitoring-fast-events-metrics-{{ ptp_events_rest_api }}_{{ context }}"}

You can monitor PTP fast events metrics from cluster nodes where the `linuxptp-daemon` is running.
You can also monitor PTP fast event metrics in the {{ product_title }} web console by using the preconfigured and self-updating Prometheus monitoring stack. {._abstract}

**Prerequisites**

*   Install the {{ product_title }} CLI `oc`.
*   Log in as a user with `cluster-admin` privileges.
*   Install and configure the PTP Operator on a node with PTP-capable hardware.

**Procedure**

1.  Start a debug pod for the node by running the following command:
    ```terminal
    $ oc debug node/<node_name>
    ```
1.  Check for PTP metrics exposed by the `linuxptp-daemon` container. For example, run the following command:
    ```terminal
    sh-4.4# curl http://localhost:9091/metrics
    ```
    ```terminal title="Example output"
    # HELP cne_api_events_published Metric to get number of events published by the rest api
    # TYPE cne_api_events_published gauge
    cne_api_events_published{address="/cluster/node/compute-1.example.com/sync/gnss-status/gnss-sync-status",status="success"} 1
    cne_api_events_published{address="/cluster/node/compute-1.example.com/sync/ptp-status/lock-state",status="success"} 94
    cne_api_events_published{address="/cluster/node/compute-1.example.com/sync/ptp-status/class-change",status="success"} 18
    cne_api_events_published{address="/cluster/node/compute-1.example.com/sync/sync-status/os-clock-sync-state",status="success"} 27
    ```
1.  Optional.
You can also find PTP events in the logs for the `cloud-event-proxy` container.
For example, run the following command:
    ```terminal
    $ oc logs -f linuxptp-daemon-cvgr6 -n openshift-ptp -c cloud-event-proxy
    ```
1.  To view the PTP event in the {{ product_title }} web console, copy the name of the PTP metric you want to query, for example, `openshift_ptp_offset_ns`.
1.  In the {{ product_title }} web console, click **Observe** -> **Metrics**.
1.  Paste the PTP metric name into the **Expression** field, and click **Run queries**.
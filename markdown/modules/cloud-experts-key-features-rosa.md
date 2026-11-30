{%- set _mod_docs_content_type = "CONCEPT" %}
# Key features of {{ product_title }} {id="cloud-experts-key-features-rosa_{{ context }}"}

The following sections show the key features of using {{ product_title }}. {{ product_title }} clusters also offer: {._abstract}

*   **Native AWS service:** Access and use Red&#160;Hat OpenShift on-demand with a self-service onboarding experience through the AWS management console.
*   **Flexible, consumption-based pricing:** Scale to your business needs and pay as you go with flexible pricing and an on-demand hourly or annual billing model.
*   **Single bill for Red&#160;Hat OpenShift and AWS usage:** Customers will receive a single bill from AWS for both Red&#160;Hat OpenShift and AWS consumption.
*   **Fully integrated support experience:** Installation, management, maintenance, and upgrades are performed by Red&#160;Hat site reliability engineers (SREs) with joint Red&#160;Hat and Amazon support and a 99.95% service-level agreement (SLA).
*   **AWS service integration:** AWS has a robust portfolio of cloud services, such as compute, storage, networking, database, analytics, and machine learning. All of these services are directly accessible through {{ product_title }}. This makes it easier to build, operate, and scale globally and on-demand through a familiar management interface.
*   **Maximum Availability:** Deploy clusters across multiple availability zones in supported regions to maximize availability and maintain high availability for your most demanding mission-critical applications and data.
*   **Cluster node scaling:** Easily add or remove compute nodes to match resource demand.
*   **Optimized clusters:** Choose from memory-optimized, compute-optimized, or general purpose EC2 instance types with clusters sized to meet your needs.
*   **Global availability:** Refer to the _Additional Resources_ for information on availability regions.

## {{ product_title }} and Kubernetes {asciidoc-title="{{ product_title }} and Kubernetes"}
In {{ product_title }}, everything you need to deploy and manage containers is bundled, including container management, Operators, networking, load balancing, service mesh, CI/CD, firewall, monitoring, registry, authentication, and authorization capabilities. These components are tested together for unified operations as a complete platform. Automated cluster operations, including over-the-air platform upgrades, further enhance your Kubernetes experience.

## Basic responsibilities {id="_basic_responsibilities"}
In general, cluster deployment and upkeep is Red&#160;Hat's or AWS's responsibility, while applications, users, and data is the customer's responsibility.

## Roadmap and feature requests {id="_roadmap_and_feature_requests"}
Visit the [{{ product_title }} roadmap](https://github.com/openshift-cs/managed-openshift/projects/2) to stay up-to-date with the status of features currently in development. Open a new issue if you have any suggestions for the product team.

## AWS region availability {id="_aws_region_availability"}
See the _Additional Resources_ for the product regional availability page for an up-to-date view of where {{ product_title }} is available.

## Compliance certifications {id="_compliance_certifications"}
{{ product_title }} is currently compliant with SOC-2 type 2, SOC 3, ISO-27001, ISO 27017, ISO 27018, HIPAA, GDPR, and PCI-DSS. We are also currently working towards FedRAMP High.

## Administrators {id="_administrators"}
A {{ product_title }} customer's administrator can manage users and quotas in addition to accessing all user-created projects.

## OpenShift versions and upgrades {id="_openshift_versions_and_upgrades"}
{{ product_title }} is a managed service which is based on OpenShift Container Platform. You can view the current version and life cycle dates in the _Additional resources_.

Customers can upgrade to the newest version of OpenShift and use the features from that version of OpenShift. Not all OpenShift features are be available on {{ product_title }}. See the Service Definition page in the _Additional resources_ for more information.
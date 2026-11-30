{%- set _mod_docs_content_type = "CONCEPT" %}
# Review cluster Operators {id="review-cluster-operators-con_{{ context }}"}

Cluster Operators are the architectural foundation for {{ product_title }} and are installed and managed by default by the Cluster Version Operator (CVO). {._abstract}

Cluster administrators can view cluster Operators in the {{ product_title }} web console from the **Administration** -> **Cluster Settings** page.


:::note

Cluster Operators are not managed by Operator Lifecycle Manager (OLM) and the software catalog. OLM and the software catalog are part of the Operator Framework used in {{ product_title }} for installing and running optional add-on Operators.

:::


Some of the following cluster Operators can be disabled before installation. For more information see cluster capabilities.
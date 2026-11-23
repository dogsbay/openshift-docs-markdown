{%- set _mod_docs_content_type = "REFERENCE" %}
# componentConfig {id="eso-component-config_{{ context }}"}

The `componentConfig` field defines configuration overrides for a specific `external-secrets` component. {._abstract}

<table>
<thead>
<tr>
  <th>Field</th>
  <th>Type</th>
  <th>Description</th>
  <th>Default</th>
  <th>Validation</th>
</tr>
</thead>
<tbody>
<tr>
  <td><code>componentName</code></td>
  <td><em>string</em></td>
  <td><code>componentName</code> identifies which <code>external-secrets</code> component this configuration applies to. Valid values are <code>ExternalSecretsCoreController</code>, <code>Webhook</code>, <code>CertController</code>, and <code>BitwardenSDKServer</code>.</td>
  <td></td>
  <td>Enum: [<code>ExternalSecretsCoreController</code>, <code>Webhook</code>, <code>CertController</code>, <code>BitwardenSDKServer</code>]<br><br>Required</td>
</tr>
<tr>
  <td><code>deploymentConfigs</code></td>
  <td><em>object</em></td>
  <td><code>deploymentConfigs</code> specifies overrides for the Kubernetes Deployment resource of this component.</td>
  <td></td>
  <td></td>
</tr>
<tr>
  <td><code>overrideEnv</code></td>
  <td><strong>EnvVar</strong> <em>array</em></td>
  <td><code>overrideEnv</code> specifies custom environment variables for this component's container. These are merged with operator-managed environment variables, with user-defined values taking precedence. Environment variable names starting with <code>HOSTNAME</code>, <code>KUBERNETES_</code> <code>EXTERNAL_SECRETS_</code>, <code>SSL_CERT_DIR</code>, and <code>SSL_CERT_FILE</code> are reserved and are not allowed.</td>
  <td></td>
  <td>The maximum number of items is 50.</td>
</tr>
<tr>
  <td><code>advancedOverrides</code></td>
  <td><em>RawExtension</em></td>
  <td><code>advancedOverrides</code> applies a raw strategic merge patch onto the Operator-generated <code>Deployment</code> specification. Do not use the <code>advancedOverrides</code> field unless you understand the impact. Setting fields outside the <code>allowlist</code> causes validation to fail and puts the <code>ExternalSecretsConfig</code> custom resource (CR) into a <code>Degraded</code> condition.<br><br>Only the following <code>Deployment</code> field paths are allowed in the <code>advancedOverrides</code> field:<br><br><ul><li><code>spec.template.spec.affinity</code></li><li><code>spec.template.spec.tolerations</code></li><li><code>spec.template.spec.nodeSelector</code></li><li><code>spec.template.spec.topologySpreadConstraints</code></li><li><code>spec.template.spec.containers[*].args</code></li><li><code>spec.template.spec.containers[*].resources</code></li></ul>If an allowed field overlaps a first-class setting in the <code>ExternalSecretsConfig</code> CR, the <code>advancedOverrides</code> value takes precedence.</td>
  <td></td>
  <td>Optional</td>
</tr>
</tbody>
</table>
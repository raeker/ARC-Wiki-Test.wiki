# Advanced Research Computing  : HPC Cluster Node Naming Conventions

## Cluster definitions:

Each cluster will have a prefix consistent with the name of the cluster.

<div class="table-wrap">

<table>
<thead>
<tr class="header">
<th>ClusterName</th>
<th>Cluster Prefix</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Armis 2</td>
<td>armis2</td>
</tr>
<tr class="even">
<td>Great Lakes</td>
<td>gl</td>
</tr>
<tr class="odd">
<td>Lighthouse</td>
<td>lh</td>
</tr>
<tr class="even">
<td><br />
</td>
<td><br />
</td>
</tr>
</tbody>
</table>

</div>



Host Naming:

<div class="table-wrap">

<table style="width:100%;">
<colgroup>
<col style="width: 30%" />
<col style="width: 40%" />
<col style="width: 28%" />
</colgroup>
<thead>
<tr class="header">
<th>Host Type</th>
<th>Format</th>
<th>Public Name (lowercase)</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Login node</td>
<td><pre><code>{cluster-prefix}-login#</code></pre></td>
<td>ClusterName</td>
</tr>
<tr class="even">
<td>Build node</td>
<td><pre><code>{cluster-prefix}-build</code></pre></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td>Transfer</td>
<td><pre><code>{cluster-prefix}-xfer#</code></pre></td>
<td>ClusterName-xfer</td>
</tr>
<tr class="even">
<td>On-campus Login Node</td>
<td><pre><code>{cluster-prefix}-campus-login</code></pre></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td><span>Compute node</span></td>
<td><pre><code>{cluster-prefix}####</code></pre></td>
<td><br />
</td>
</tr>
<tr class="even">
<td>slurmctld</td>
<td><div class="content-wrapper">
<br />

<p>"clusterprefix"ctld (eg. glctld)</p>
</div></td>
<td><br />
</td>
</tr>
<tr class="odd">
<td>slurmdbd</td>
<td><p>"clusterprefix"dbd</p></td>
<td><p><br />
</p></td>
</tr>
<tr class="even">
<td>Globus</td>
<td>umich#ClusterName</td>
<td>umich#ClusterName</td>
</tr>
</tbody>
</table>

</div>



## Great Lakes Node Ranges

<div class="table-wrap">

| **Range** | Node Type                  |
| --------- | -------------------------- |
| 0000-0999 | Large Memory Nodes         |
| 1000-1499 | Double-Precision GPU Nodes |
| 1500-1999 | Single-Precision GPU Nodes |
| 2000-2999 | Visualization Nodes        |
| 3000-3999 | Standard Compute Nodes     |
| 4000-9999 | Reserved for Future Use    |

</div>

## Armis2 Node Ranges

<div class="table-wrap">

| Range     | Node Type              |
| --------- | ---------------------- |
| 0000-0099 | Large Memory Nodes     |
| 0100-0199 | GPU Nodes              |
| 0200-0999 | Standard Compute Nodes |
| 8000-8999 | Faculty-owned Nodes    |

</div>

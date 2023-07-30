![Versatile Data Kit](https://github.com/vmware/versatile-data-kit/blob/main/support/images/versatile-data-kit.svg#gh-light-mode-only)
![Versatile Data Kit](https://github.com/vmware/versatile-data-kit/blob/main/support/images/versatile-data-kit.svg#gh-dark-mode-only)

<p align="center">
    <a href="https://github.com/vmware/versatile-data-kit/pulse" alt="Activity">
        <img src="https://img.shields.io/github/commit-activity/m/vmware/versatile-data-kit" /></a>
    <a href="https://github.com/vmware/versatile-data-kit/contributors" alt="Last Activity">
        <img src="https://img.shields.io/github/last-commit/vmware/versatile-data-kit" alt="Last Activity"></a>
    <a href="https://github.com/vmware/versatile-data-kit/blob/main/LICENSE" alt="License">
        <img src="https://img.shields.io/github/license/vmware/versatile-data-kit" alt="license"></a>
    <a href="https://github.com/pre-commit/pre-commit">
        <img src="https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white" alt="pre-commit"></a>
    <a href="https://github.com/vmware/versatile-data-kit">
        <img src="https://gitlab.com/vmware-analytics/versatile-data-kit/badges/main/pipeline.svg" alt="build status"></a>
    <a href="https://twitter.com/intent/tweet?text=Wow: @VDKProject">
        <img src="https://img.shields.io/twitter/url?style=social&url=https%3A%2F%2Ftwitter.com%2FVDKProject" alt="twitter"/></a>
     <a href="https://www.youtube.com/channel/UCasf2Q7X8nF7S4VEmcTHJ0Q">
        <img alt="YouTube Channel Subscribers" src="https://img.shields.io/youtube/channel/subscribers/UCasf2Q7X8nF7S4VEmcTHJ0Q?style=social"></a>

<!-- TODO: code coverage -->
</p>


<p align="center">
  <span> 🧑‍💻 Develop </span> <span> ▶️ Run </span> <span> 📊 Manage </span> <br>
   <span>data workloads<span>
</p>

---

<div align="left">
    <span><strong>🎯 Write shorter code, more readable, and faster to create. 🎯</strong></span><br>
</div>
<div align="right">
    <span><strong>🔄 Ready-to-use data ETL/ELT patterns make Data Engineering with VDK efficient. 🔄</strong></span><br>
</div>
<div align="center">
    <span><strong>🧩 Lego-like extensibility and easy-to-combine plugins for customizable solutions. 🧩</strong></span><br>
</div>
<div align="left">
    <span><strong>🚀 Single click deployment to production for speedy deliveries. 🚀</strong></span><br>
</div>
<div align="right">
    <span><strong>🛠️️ Operate and monitor using Operations UI for smooth oversight 🛠️</strong></span><br>
</div>

---

<h3 align="center">Introduction to the VDK SDK</h1>

<table width="100%" >
  <tr>
    <td width="50%" >
    <ul>
  <li>A toolset enabling you to run your data jobs.</li> 
  <li>Write any code using Python or SQL.</li>
  <li>VDK abstractions to simplify data ingestion and data processing.</li>
  <li>Modular: use only what you need. Extensible: build what you miss.
</ul>
<hr>
<p><b>Get started with VDK SDK:</b></p> 
<span>&#10145; Install Quickstart VDK. Only requirement is Python 3.7+.</span><br>
<pre><code class="bash">pip install quickstart-vdk
vdk --help</code></pre>
<span>&#10145; Develop your <a href="https://github.com/vmware/versatile-data-kit/wiki/First-Data-Job">First Data Job</a> if you are impatient to start quickly.</span><br>
    </td>
    <td width="50%" >
    <img src="https://github.com/vmware/versatile-data-kit/assets/2536458/a072d4c0-dabf-46df-b8a4-b54728731d81" alt="vdk-introduction"  >
    </td>
  </tr>
</table>

<h3 align="center">Data Ingestion</h1>

<table width="100%" >
  <tr>
    <td width="50%" >
    <ul>
  <li>Extract data from various sources (HTTP APIs, Databases, CSV, etc.).</li> 
  <li>Ensure data fidelity with minimal transformations.</li>
  <li>Load data to your preferred destination (database, cloud storage).</li>
</ul>
<hr>
<p><b>Get started with ingesting data:</b></p> 
<span>&#10145;  <a href="https://github.com/vmware/versatile-data-kit/wiki/Ingesting-data-from-REST-API-into-Database">Ingesting data from REST API into Database</a> </span><br>
<span>&#10145;  <a href="https://github.com/vmware/versatile-data-kit/wiki/Ingesting-data-from-DB-into-Database">Ingesting data from DB into Database</a></span><br>
<span>&#10145;  <a href="https://github.com/vmware/versatile-data-kit/wiki/Ingesting-local-CSV-file-into-Database">Ingesting local CSV file into Database</a></span><br>
<span>&#10145;  <a href="https://github.com/vmware/versatile-data-kit/blob/main/examples/incremental-ingest-from-db-example/README.md">Incremental ingestion using Job Properties</a></span><br>
    </td>
    <td width="50%" >
    <img src="https://github.com/vmware/versatile-data-kit/assets/2536458/a072d4c0-dabf-46df-b8a4-b54728731d81" alt="vdk-introduction"  >
    </td>
  </tr>
</table>



<h3 align="center">Data Transformation</h1>

<table width="100%" >
  <tr>
    <td width="50%" >
    <ul>
  <li>SQL and Python parameterized transformations.</li> 
  <li>Extensible templates for data modeling.</li>
  <li>Creates a dataset or table as a product.</li>
`</ul>`
<hr>
<p><b>Get started with ingesting data:</b></p> 
<span>&#10145;  <a href="https://github.com/vmware/versatile-data-kit/wiki/Data-Modeling:-Treating-Data-as-a-Product">Data Modeling: Treating Data as a Product</a> </span><br>
<span>&#10145;  <a href="https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database">Processing data using SQL and local database</a></span><br>
<span>&#10145;  <a href="https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples">Processing data using Kimball warehousing templates</a></span><br>
    </td>
    <td width="50%" >
    <img src="https://github.com/vmware/versatile-data-kit/assets/2536458/a072d4c0-dabf-46df-b8a4-b54728731d81" alt="vdk-introduction"  >
    </td>
  </tr>
</table>





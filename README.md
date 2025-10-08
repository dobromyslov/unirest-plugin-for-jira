# 🧩 Unirest Library for Jira Data Center

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE.txt)
[![Jira](https://img.shields.io/badge/Platform-Jira%20Data%20Center-blue)](https://www.atlassian.com/software/jira/data-center)
[![Unirest](https://img.shields.io/badge/Unirest-4.5.1-brightgreen)](https://kong.github.io/unirest-java/)

Simplifies **ScriptRunner** script migration from **Jira Data Center** to **Jira Cloud**.

This plugin publishes the **Unirest** library via **Jira OSGi**, allowing seamless transition from ScriptRunner 
on-premise scripts to ScriptRunner for Jira Cloud.

🔗 **More details about this plugin in my article:**  
[Jira Data Center: Get REST Integrations Ready for the Cloud with Unirest](https://medium.com/@dobromyslov/jira-data-center-get-rest-integrations-ready-for-the-cloud-with-unirest-8641edb06641)

---

## 📚 Table of Contents

- [What's the Problem?](#-whats-the-problem)
- [Why Unirest?](#-why-unirest)
- [Why Use a Plugin Instead of Adding JARs?](#-why-use-a-plugin-instead-of-adding-jars)
- [What Does It Provide?](#-what-does-it-provide)
- [Build & Installation](#%EF%B8%8F-build--installation)
- [Using Unirest in ScriptRunner Scripts](#-using-unirest-in-scriptrunner-scripts)
- [Script Examples](#-script-examples)
    - [GET](#get-example)
    - [POST](#post-example)
    - [PUT](#put-example)
    - [DELETE](#delete-example)
- [Testing on a Local Jira Server](#-testing-on-a-local-jira-server)
- [License](#%EF%B8%8F-license)

---

## 🚨 What's the Problem?

Atlassian announced that **Data Center products will reach end-of-life by March 2029**, pushing all users toward **Atlassian Cloud**.

This means all **ScriptRunner** scripts must be rewritten to support **ScriptRunner Cloud**.

➡️ See:
- [Migration process](https://docs.adaptavist.com/scriptrunner-common-files/migration-docs/rewrite-scripts-for-cloud-hints-and-tips/unirest-library)
- [Technical background](https://docs.adaptavist.com/sr4jc/latest/get-started/technical-background)

However, ScriptRunner Cloud recommends using **Unirest** for REST API access — a library that is **not available** in ScriptRunner for Data Center.

🧠 **Solution:** This plugin provides Unirest for Jira Data Center via OSGi.

---

## 💡 Why Unirest?

- ✅ Cross-platform and language-agnostic.
- ☁️ Embedded in ScriptRunner for Atlassian Cloud.
- 🔓 Avoids vendor lock-in and allows easy migration from Groovy to other environments (e.g., YouTrack, GitLab Issues).

---

## ⚙️ Why Use a Plugin Instead of Adding JARs?

1. Placing Unirest JARs into `/opt/atlassian/jira/WEB-INF/lib` can conflict with Jira’s internal dependencies (e.g., Jackson).
2. Installing via UPM doesn’t require restarting Jira nodes.

---

## 📦 What Does It Provide?

Publishes the following packages from `com.konghq:unirest-java-core:4.5.1`:

- `kong.unirest.core.*`
- `kong.unirest.core.java.*`
- `kong.unirest.core.json.*`

And from `com.konghq:unirest-modules-jackson:4.5.1`:

- `kong.unirest.modules.jackson.*`

> 🧱 Includes a private embedded **Jackson v2.19.1**, isolated from Jira’s libraries to avoid version conflicts.

---

## 🛠️ Build & Installation

1. Set up the Atlassian Plugin SDK
   → [How to install the Atlassian Plugin SDK in 2025](https://medium.com/@dobromyslov/how-to-install-the-atlassian-plugin-sdk-b5a3cdb91488)
2. Build the plugin:

   ```bash
   atlas-mvn package -P production
   ```
3. Install the plugin:

    * **Option 1:** Upload `target/unirest-plugin-for-jira-1.0.0.jar` via **UPM**.
    * **Option 2:** Copy it to your Jira shared directory:

      ```
      /your-jira-cluster-SHARED-home-directory/plugins/installed-plugins/
      ```

      and restart Jira nodes.

---

## 💻 Using Unirest in ScriptRunner Scripts

If you develop [ScriptRunner scripts as a plugin](https://docs.adaptavist.com/sr4js/latest/best-practices/write-code/create-a-script-plugin),
add Unirest dependencies to your `pom.xml`:

```xml
<dependencyManagement>
  <dependencies>
    <!-- https://mvnrepository.com/artifact/com.konghq/unirest-java-bom -->
    <dependency>
      <groupId>com.konghq</groupId>
      <artifactId>unirest-java-bom</artifactId>
      <version>4.5.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>com.konghq</groupId>
    <artifactId>unirest-java-core</artifactId>
    <scope>provided</scope>
  </dependency>
  <dependency>
    <groupId>com.konghq</groupId>
    <artifactId>unirest-modules-jackson</artifactId>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

Then resolve Maven dependencies or rebuild your project.

---

## ✍️ Script Examples

1. Install the plugin via UPM.
2. Use `com.onresolve.scriptrunner.runner.customisers.WithPlugin` to import Unirest classes from the plugin.
3. See the [official Unirest documentation](https://kong.github.io/unirest-java/requests/) for details.

### GET Example

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin

@WithPlugin('com.dobromyslov.jira.plugins.unirest-plugin-for-jira')
import kong.unirest.core.Unirest

final response = Unirest.get("http://localhost:2990/rest/api/2/issue/{issueIdOrKey}")
  .header("Authorization", "Bearer YOUR_ACCESS_TOKEN")
  .header("Accept", "application/json")
  .routeParam("issueIdOrKey", "TEST-123")
  .asJson()

if (response?.status == 200) {
  def issueData = response.body.object
  log.warn("Issue Summary: ${issueData.getJSONObject('fields')?.getString('summary')}")
} else {
  log.error("Failed to retrieve issue: ${response?.statusText}")
}
```

### POST Example

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin

@WithPlugin('com.dobromyslov.jira.plugins.unirest-plugin-for-jira')
import kong.unirest.core.Unirest

final jsonBody = [
  fields: [
    project: [ key: "TEST" ],
    summary: "New issue created via Unirest",
    issuetype: [ name: "Task" ],
    description: "Description of the new issue"
  ]
].toPrettyString()

final response = Unirest.post("http://localhost:2990/rest/api/2/issue")
  .header("Authorization", "Bearer YOUR_ACCESS_TOKEN")
  .header("Content-Type", "application/json")
  .body(jsonBody)
  .asJson()

if (response?.status == 201) {
  log.warn("Issue created successfully: ${response.body.object.getString('key')}")
} else {
  log.error("Failed to create issue: ${response?.statusText}")
}
```

### PUT Example

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin

@WithPlugin('com.dobromyslov.jira.plugins.unirest-plugin-for-jira')
import kong.unirest.core.Unirest

final jsonBody = [
  fields: [
    summary: "Updated summary via Unirest",
    description: "Updated description"
  ]
].toPrettyString()

final response = Unirest.put("http://localhost:2990/rest/api/2/issue/{issueIdOrKey}")
  .header("Authorization", "Bearer YOUR_ACCESS_TOKEN")
  .header("Content-Type", "application/json")
  .routeParam("issueIdOrKey", "TEST-123")
  .body(jsonBody)
  .asJson()

if (response?.status == 204) {
  log.warn("Issue updated successfully")
} else {
  log.error("Failed to update issue: ${response?.statusText}")
}
```

### DELETE Example

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin

@WithPlugin('com.dobromyslov.jira.plugins.unirest-plugin-for-jira')
import kong.unirest.core.Unirest

final response = Unirest.delete("http://localhost:2990/rest/api/2/issue/{issueIdOrKey}")
  .header("Authorization", "Bearer YOUR_ACCESS_TOKEN")
  .routeParam("issueIdOrKey", "TEST-123")
  .asEmpty()

if (response?.status == 204) {
  log.warn("Issue deleted successfully")
} else {
  log.error("Failed to delete issue: ${response?.statusText}")
}
```

---

## 🧪 Testing on a Local Jira Server

Run:

```bash
atlas-mvn jira:debug
```

This will automatically:

* Download and start Jira Data Center
* Install ScriptRunner
* Install the Unirest plugin

Check the Unirest packages in the OSGi viewer:
👉 [http://localhost:2990/jira/plugins/servlet/upm/osgi](http://localhost:2990/jira/plugins/servlet/upm/osgi)

**Login credentials:**

```text
Username: admin
Password: admin
```

Then open the ScriptRunner console:
[http://localhost:2990/jira/plugins/servlet/scriptrunner/admin/console](http://localhost:2990/jira/plugins/servlet/scriptrunner/admin/console)

Try this simple test:

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin

@WithPlugin('com.dobromyslov.jira.plugins.unirest-plugin-for-jira')
import kong.unirest.core.Unirest

final response = Unirest.get("https://google.com").asString()

if (response?.status == 200) {
  log.warn("Response OK: ${response.body}")
} else {
  log.error("Request failed: ${response?.statusText}")
}
```

---

## ⚖️ License

**MIT License** © 2025 [Slava Dobromyslov](mailto:slava@dobromyslov.com)

---
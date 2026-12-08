# Upgrading a mine's build (deployer guide, 5.2.0 line)

This guide is for people who run a mine (humanmine, flymine and similar) whose `build.gradle` uses the InterMine Gradle plugin (`classpath group: 'org.intermine', name: 'plugin', version: ...`). It is written for the **5.2.0 release line**, branch `release/5.2.0-candidate` of https://github.com/gmicklem/intermine: a minor release, built with Gradle 6.9.4 on JDK 8. A mine can stay on Gradle 4.9 or move to 6.9.4 with it. Either way its build files need a few small edits, so it is not a drop-in update; see [5.0.x, 5.1.0 or 5.1.1 to 5.2.0](#50x-510-or-511-to-520).

The breaking release, **6.0.0** (Gradle 8.14.6, JDK 17), is on the `maint-2026` branch, and its guide is there; see [5.2.0 to 6.0.0](#520-to-600).

Neither has been released yet. `maint-2026` is the 6.0.0 line: its tree is versioned 6.0.0, so its artifacts are called 6.0.0 and are not mistaken for the 5.2.0 release. If you test against `mavenLocal()`, make sure that the 5.2.0 artifacts in `~/.m2` come from this branch (or use `-Dmaven.repo.local=<dir>` for each line).

The sources are the maintainers' planning notes (`decisions/gradle-upgrade-path.md` and `baselines/intermine-gradle-6.9.4-deprecations.md` in https://github.com/gmicklem/intermine-planning), a smoke build of a copy of flymine on Gradle 6.9.4 with the 5.2.0 plugin, and the conversion of HumanMine and FlyMine to the 6.0 line. Line numbers below are those of the flymine copy (humanmine is the same, a few lines apart).

## Which versions go together

| InterMine plugin | Gradle in the mine | JDK | Status |
|---|---|---|---|
| 5.0.x, 5.1.0 | 4.9 | 8 | the current mines |
| 5.2.0 | 4.9 (checked) or 6.9.4 (checked); **6.9.4 is recommended** | 8 (Gradle 6.9.4 does not run on JDK 17) | this branch, `release/5.2.0-candidate`; not yet released |
| 6.0.0 | 8.14.6 | build: 17 (8 still works, 21 checked); run: 8, 17 or 21 | branch `maint-2026`, the 6.0.0 line; not yet released; see [5.2.0 to 6.0.0](#520-to-600) |

Plugin 6.0.0 needs Gradle 8.14 in the mine: the plugin is compiled against Gradle's own Groovy, and a plugin built for a newer Groovy fails on an older Gradle. Plugin 5.2.0 is built so that it still runs on Gradle 4.9. A mine that pins `imVersion=5.2.+` picks up any 5.2.x plugin automatically (a mine that pins `5.1.+`, as flymine does, must change the pin to move to this line), and cannot pick up 6.0.0 by accident; a mine that pins `5.0.+` stays on 5.0.x.

## Three edits that almost every mine needs

HumanMine and FlyMine needed these three changes in their own build files, on either line. Each is explained in the step list below.

1. **Delete `inputs.sourceFiles.stopExecutionIfEmpty()`** from the `copyMineProperties` task in the root `build.gradle` (flymine line 50, humanmine line 53). Gradle 5.0 removed the method, so a mine does not configure on Gradle 5, 6.9.4, 7 or 8 until the line is gone; only Gradle 4.9 still has it. An empty `Copy` is skipped by Gradle itself, so nothing replaces it.
2. **Gretty.** `webapp/build.gradle` applies gretty from a script on raw.githubusercontent.com, and that script fetches gretty 2.0.0 from jcenter, which is dead. The mine does not configure on any Gradle. Remove the `apply from` line and the `gretty { }` block; the `cargo` plugin deploys. On Gradle 4.9 only, you can instead copy the script and point it at `mavenCentral()` (step 4 below).
3. **The Sequence Ontology paths** `soTermListFilePath` and `soAdditionFilePath` in `dbModelConfig { }` of `dbmodel/build.gradle`. The 5.2.0 plugin (this branch) hands these strings to Ant unchanged (`createSoModel` in `plugin/src/main/groovy/org/intermine/plugin/dbmodel/DBModelPlugin.groovy`), and Ant resolves a relative path against the working directory of the Gradle daemon's JVM. That is the mine's root only by luck of how the daemon was started: on a Gradle 8 daemon on JDK 9 or later it is the daemon's own directory (`Could not find file containing SO terms ...`). Write them as absolute paths: `"$rootDir/dbmodel/resources/so_terms"` and `"$rootDir/dbmodel/build/so_additions.xml"` (or `rootProject.file('dbmodel/resources/so_terms').absolutePath`; `file(...)` and `project.file(...)` inside `dbmodel/build.gradle` are relative to `dbmodel/`, not to the root). The 6.0.0 plugin resolves relative paths against the mine's root itself, so both forms work there.

## Two deployer warnings for the webapp (both lines)

These are about what runs in Tomcat, not about the build. They apply to the 5.2.0 line (this branch) and to 6.0.0 alike, and to any mine that has its own JSPs, displayers or `web.properties` entries.

### Tomcat rejects Java keywords as EL property names

Tomcat 8.5.100 and later, and 9.0.x, refuse an EL expression that uses a Java keyword as a property name, such as `widget.class`, `dec.boolean` or `${short ...}`. Older 8.5.x releases accepted them. The message in `catalina.out` is a `JasperException` that ends:

```
The identifier [class] is not a valid Java identifier as required by section 1.19 of the EL specification
```

**How it looks.** The server starts and most pages work. A page that contains the bad expression either fails with a 500, or returns 200 with the failing tile left blank. In InterMine itself the list widgets, the template pages and the My Data lists were affected (`widget.jsp`, `template.jsp`, `historyBagView.jsp`, `objectView.jsp` and `tablePageLinks.jsp` in intermine-webapp, and `model/dataSourceShort.jsp` in bio-webapp; the sweep below found 10 expressions in these six files, before the fixes). The pages are compiled when they are first requested, so a deploy that "works" can still hide the problem until someone opens the page.

**InterMine's own JSPs are fixed**: commits `9f2076d604` (`widget.jsp`, and the two functions), `08d84fdd0f` (`template.jsp`) and `9fe4cc40b2` (`historyBagView.jsp`, `objectView.jsp`, `tablePageLinks.jsp`, `dataSourceShort.jsp`) on `release/5.2.0-candidate`; 6.0.0 has the same fixes in its own commits. A mine that takes the fixed InterMine webapp is clean for the pages that come from InterMine. **A mine's own JSPs can still have the same patterns**: the files in `webapp/src/main/webapp/model/*.jsp`, custom displayers, and any JSP or tag that overrides one of InterMine's.

**The fix patterns:**

| Before | After |
|---|---|
| `${dec.boolean}` | `${dec['boolean']}` (bracket notation, for any keyword: `dec['short']`, `pageScope['short']`) |
| `${object.class.name}` | `${imf:className(object)}` |
| `${object.class.simpleName}` or a type name taken from `.class` | `${imf:simpleClassName(object)}` |
| `${short}` or another keyword used as a variable name (`<c:set var="short" ...>`) | rename the variable (`shortName`) everywhere it is used |

`imf:className` and `imf:simpleClassName` are in `WEB-INF/functions.tld` of the InterMine webapp (functions of `WebUtil`). A JSP needs the usual directive, which most InterMine JSPs already have:

```
<%@ taglib uri="/WEB-INF/functions.tld" prefix="imf" %>
```

**Find them before your users do: `ElSweep`.** `ElSweep.java` parses every `${...}` and `#{...}` expression in the `.jsp`, `.jspf`, `.jspx`, `.tag` and `.tagx` files of a source tree with Tomcat's own EL parser (`jasper-el`), without deploying anything. It is part of this repository, in [`docs/tools/`](tools/) of this branch: [`ElSweep.java`](tools/ElSweep.java) and its [README](tools/README-el-sweep.md). It needs a JDK (8 or later) and two jars from the `lib/` directory of the Tomcat you deploy on, `el-api.jar` and `jasper-el.jar`; use the jars of that Tomcat version, because the check differs between versions. Run it from a directory that holds no untrusted `.class` files (the commands below take `docs/tools/ElSweep.java` from an InterMine checkout, `$IM`):

```bash
IM=/path/to/intermine                              # a checkout of this repository
TOMCAT_LIB=/path/to/apache-tomcat-9.0.x/lib        # or copy the two jars out of the container image
CP=$TOMCAT_LIB/el-api.jar:$TOMCAT_LIB/jasper-el.jar
mkdir -p /tmp/elsweep/out
javac -cp $CP -d /tmp/elsweep/out $IM/docs/tools/ElSweep.java
java -cp /tmp/elsweep/out:$CP ElSweep /path/to/mine/webapp/src/main/webapp
```

Pass one or more directories (for example also a checkout of `intermine/webapp/src` to see InterMine's own). Each failure is one line, `BAD file:line expression -> message`, followed by `files=N expressions=M failures=K`; the exit status is 1 if there is any failure. It takes seconds: with the `el-api.jar` and `jasper-el.jar` of Tomcat 8.5.100 it reads 239 files and about 3780 expressions in `intermine/webapp/src` and `bio/webapp/src` of this branch, found 10 failures at `e8035a509e` (before the fixes), and finds none at the head of the branch. `fn:` and `imf:` functions are not loaded, so the tool answers them with a stub and drops the resulting argument-count messages; that cannot hide a keyword failure.

**Stop-gap.** Tomcat can be told not to check identifiers, by a system property in `CATALINA_OPTS` (or `JAVA_OPTS`):

```
-Dorg.apache.el.parser.SKIP_IDENTIFIER_CHECK=true
```

This only hides the problem: it switches off a check in the container that every later Tomcat configuration, and every other EL implementation, may apply again. Use it to get a site back while you fix the JSPs, then remove it.

### cdn.intermine.org is gone

`https://cdn.intermine.org` no longer answers. Up to 5.1.0 the InterMine webapp took its JavaScript and CSS from it in three places, so a mine built from an InterMine without the fix loses its scripts and styles (`jQuery is not defined` in the browser, and the list upload confirmation page waits for ever on "Verifying identifiers"):

- `head.cdn.location = https://cdn.intermine.org` in `WEB-INF/global.web.properties`, and every `head.js.*` / `head.css.*` property whose value starts with `CDN/` (`CDN` was replaced by `head.cdn.location` in `WebUtil.getHeadResources`): imjs, jQuery, underscore, Backbone, Q, the API loader, im-tables, the list widgets, pomme.js, font-awesome, bootstrap for the list pages, and the component-400 bundle that the bag upload confirm page loads;
- `htmlHead.jsp` and `layout.jsp`, which passed the same location on to the JavaScript libraries as `CDN.server`;
- the JavaScript code generator for queries and templates (`WebserviceJavaScriptCodeGenerator`), whose generated `<script src>` defaulted to `http://cdn.intermine.org`.

**What the fix does** (issues im-jqz.43, im-jqz.45 and im-jqz.46; commits `5f6fa46a56` and `698ef08a70` (assets and generated JavaScript), `24ce5ae361` (logo) and `18179fbc2a` (third-party hosts) on `release/5.2.0-candidate`; 6.0.0 has the same behaviour). The webapp serves its own copies, byte for byte from the public `intermine/CDN` repository, so a mine needs no external CDN for its own pages and works on an intranet:

- The files are in `<webapp>/vendor/` (`intermine/webapp/src/main/webapp/vendor/`, same layout as the old CDN). `vendor/README.md` lists every library with its version, path and the pages that use it; `vendor/SHA256SUMS` has the SHA-256 of each file (`sha256sum -c SHA256SUMS` from that directory checks the copy).
- A `head.js.*` / `head.css.*` value that starts with `CDN/` is served from `<webapp>/vendor/...`: `head.js.all.Ae = CDN/js/intermine/imjs/3.18.1/im.js` becomes `<webapp>/vendor/js/intermine/imjs/3.18.1/im.js` (`WebUtil.resolveHeadResourceUrl`). The `global.web.properties` of InterMine keep their `CDN/` values.
- `head.cdn.location` is removed. A mine that still sets it in its `web.properties` gets one warning in the log (`The web property head.cdn.location (...) is ignored: the libraries are served by the webapp itself from /vendor/`) and the value is not used.
- An absolute `http(s)://cdn.intermine.org/...` URL in a mine's own `head.*` property is mapped to the bundled copy of the same path, with a warning (`Head resource ... names the defunct cdn.intermine.org, using the copy bundled in the webapp instead`). It works, but only for files that `vendor/` has; change the value to the `CDN/` form.
- `htmlHead.jsp` and `layout.jsp` point the JavaScript libraries (`CDN.server`, the API loader's root) at `<context>/vendor`, and the code snippet generator now emits the mine's own im-tables 2.2.0-beta (`<mine>/vendor/js/intermine/im-tables/2.2.0-beta/imtables.js` and `main.sandboxed.css`, with the 2.x `imtables.loadTable` API) instead of a script from a third-party host. It also links the mine's `css/im-tables-fonts.css`, and `/vendor/fonts/*` is served with CORS headers, so a snippet pasted into another site contacts no host but the mine.
- `branding.images.logo` defaults to `images/intermine-logo-45x45.png`, a file of the webapp (rawgit, where the old default lived, has been shut down). The `/service/branding` web service is read by clients on other sites, so it turns every `branding.images.*` value without a scheme into a full URL under the mine's base URL (`images/logo.png` becomes `<base URL of the webapp>/images/logo.png`); an absolute or protocol-relative value is returned as it is.
- The only third-party script left is the Google Charts loader, `https://www.gstatic.com/charts/loader.js` (`head.js.bagDetails.Ca`), and only on the list analysis page (`bagDetails.do`): the vendored list-widgets 2.1.4 draws its charts with `google.visualization` and does not start without it. No other page contacts Google. A mine that must not contact Google has to replace the list widgets app: without the loader the list analysis page stops with `google is not defined`. Google Analytics only loads when `google.analytics.id` is set and the visitor agreed to tracking.
- Two things stay as shipped inside the vendored files: a json3 fallback for Internet Explorer 7 and older in imjs and im-tables that names `cdn.intermine.org` and never runs in a supported browser, and the im-tables stylesheet's request to `netdna.bootstrapcdn.com` for icon fonts, which `css/im-tables-fonts.css` overrides with the fonts in `vendor/fonts`. See `vendor/README.md`, "Known remaining external references".

**What a deployer checks**, in the mine's own source tree:

```bash
grep -rn cdn.intermine.org webapp/                  # JSPs, JS, CSS, properties
grep -rn "head.cdn.location\|CDN/" webapp/src/main/webapp/WEB-INF/web.properties
```

- A mine that does not touch `head.*` needs nothing.
- A mine that overrides `head.js.*` or `head.css.*` and keeps a `CDN/` prefix gets the bundled copy, so the entry works if the file is in `vendor/`. Check the path against `vendor/README.md`: a `CDN/` path that the old CDN had and `vendor/` has not is a 404.
- A mine that **hosts its own CDN mirror** (it sets `head.cdn.location` to its own server) must change the entries: `head.cdn.location` is ignored now, so `CDN/` no longer reaches the mirror. Write those entries as absolute URLs of the mirror (`https://static.example.org/js/...`), which are used as they are, or as `CDN/` to take the bundled copy.
- A custom JSP, displayer or JavaScript file of the mine that loads from `cdn.intermine.org` must be edited by hand; the mapping above only covers `head.*` properties. Replace the reference with a path under the mine's own `js/` and `css/`, with a `vendor/` file (`<c:url value="/vendor/js/..."/>`), or with a pinned cdnjs URL (`https://cdnjs.cloudflare.com/ajax/libs/<library>/<exact version>/<file>`, with an `integrity=` hash if it is written into a JSP).

## 5.0.x, 5.1.0 or 5.1.1 to 5.2.0

This is the minor release: a mine can keep Gradle 4.9, but its build files need a few small edits (next paragraph). This branch (the last Gradle 6.9.4 state; its plugin is compiled with Gradle 6.9.4) was checked in a mine on **Gradle 4.9**: the plugin loads, the build configures, and the tasks `tasks`, `createSoModel` and (in `webapp`) `mergeProperties` start. It was also checked on **Gradle 6.9.4**, with the changes below. Those checks do not cover the packaging and security fixes listed under "What else changes for a mine", which were added to the branch later; the only plugin change among them is that `DBModelPlugin` excludes `intermine.properties` from the jar of the mine's `dbmodel` project (`project.tasks.named('jar')`, available since Gradle 4.9), and it has not been run in a mine. Loading data, `buildDB` of a full mine and deploying to Tomcat were not run for this line, and this branch needs JDK 8.

So, to configure on Gradle 4.9, nothing is required except `imVersion` and `bioVersion`, with one exception that does not depend on InterMine: a `webapp/build.gradle` that still has the `gretty` line (step 4) does not configure on any Gradle today, 4.9 included, because jcenter is gone. A mine that builds its war on this line also needs, on a fresh checkout, step 7 (run `copyWebappContent` once first), on Gradle 4.9 as on 6.9.4, and step 5 where the build's JVM does not start in the mine's root. Step 6 (`webXml`) is optional on both: the war has its `web.xml` without it, and with it a build that skipped step 7 fails instead of writing a war without `web.xml` (built on 8 December 2026, see step 6). To move the mine to Gradle 6.9.4, which shows every deprecation that 8.14 will turn into an error:

1. Set `imVersion` and `bioVersion` in the mine's `gradle.properties` to `5.2.0`.
2. Update the wrapper: `./gradlew wrapper --gradle-version 6.9.4 --distribution-type bin`.
3. Delete the line `inputs.sourceFiles.stopExecutionIfEmpty()` (flymine `build.gradle:50`, humanmine `build.gradle:53`). **Gradle 5.0 removed that method, so without this edit a mine does not configure on any Gradle from 5.0 on.** It is the only edit that is needed to configure on 6.9.4: an empty `Copy` task is skipped as `NO-SOURCE` by Gradle itself.
4. Deal with the `gretty` line (flymine `webapp/build.gradle:2`): an `apply from: https://raw.githubusercontent.com/akhikhl/gretty/...` script. Its buildscript resolves `org.akhikhl.gretty:gretty:2.0.0` from jcenter, which is dead (it returned 403 in the smoke build), so the build cannot configure. This is not a Gradle-version problem, and it hits a mine on Gradle 4.9 as well. Two ways out:
   - **Remove gretty** (what InterMine recommends): delete the `apply from` line and the `gretty { }` block of the same file. The `cargo` plugin does the deployment. Gretty was already dropped from testmine in InterMine's own `RELEASE_NOTES` because it does not work with Gradle 4.9, and the script is an unpinned remote file.
   - **Keep gretty**: gretty 2.0.0 itself is on Maven Central, only the script looks for it in jcenter. Save the script in the mine's repository (from a fixed commit of akhikhl/gretty, not `master`), change the `jcenter()` in its `buildscript { repositories { } }` to `mavenCentral()`, and point the `apply from:` at that copy. This was not tried here. Gretty 2.0.0 dates from the Gradle 4 era and is not known to work on Gradle 6.9.4 or 8.14, so it is a stop-gap for a mine that stays on Gradle 4.9; the 6.0.0 steps remove it.
5. In `dbmodel/build.gradle`, make `soTermListFilePath` and `soAdditionFilePath` absolute (`"$rootDir/..."`, see "Three edits" above). The 5.2.0 plugin does not resolve them. It is not needed while the daemon happens to start in the mine's root, but it is cheap and it carries over to 6.0.0.
6. **Optional: set `webXml` on the mine's war task** (a mine of this line composes its war in a `warWebApp` task of `webapp/build.gradle`; flymine `webapp/build.gradle:38-44`). In the testbed's build of the 5.2.0 line (Gradle 6.9.4) the war that came out had no `web.xml` at all: it deployed, Tomcat logged success, and every request returned 404 because no servlet mapping existed. That is the first war of a fresh checkout (step 7), and the build reports no error. The real file, with the struts and tiles additions of the mine's model merged in by `addStrutsConfig`, is `build/explodedWebApp/WEB-INF/web.xml`. When it exists, the `from` of `warWebApp` puts it into the war without any `webXml` (see the check below); naming it as `webXml` as well makes the build stop when it does not exist. Point `webXml` at it, **and** exclude it from the `from`, so that the war is not offered the entry twice (two overlapping `web.xml` entries, which `unzip` refuses as a possible zip bomb; the plugin of this branch sets `duplicatesStrategy = EXCLUDE`, which should also drop the second one, but that combination was not run, and the `exclude` is what was tested):

   ```groovy
   task warWebApp(type: War) {
       dependsOn 'copyWebappContent'
       description "Create the war from the build/explodedWebAppDir directory"
       from "${explodedWebAppDir}"
       exclude "WEB-INF/web.properties", "WEB-INF/web.xml"                 // was: exclude "WEB-INF/web.properties"
       webXml = file("${explodedWebAppDir}/WEB-INF/web.xml")               // new
       webInf { from "${mergePropsDir}" }
   }
   ```

   This is on the 5.2.0 line only: the 6.0.0 plugin composes the war itself and sets `web.xml` (the maint-2026 guide, see [5.2.0 to 6.0.0](#520-to-600), has the steps), so the line goes away with the rest of `warWebApp`.

   Checked by building on 8 December 2026: HumanMine `master` (upstream, `afdd8e9`) with plugin and artifacts 5.2.0 on JDK 8, on its own Gradle 4.9 (steps 1, 4 and 5) and on Gradle 6.9.4 (steps 1 to 5), every build from a fresh copy, `buildDB` into an empty database and then `war`; the 16 sources of humanmine-bio-sources were taken out of `project.xml`, because their jars are not InterMine artifacts. The result is the same on both Gradles. Without this step and with step 7, the war is complete: 67 MB, 2690 files, 122 jars in `WEB-INF/lib`, one `WEB-INF/web.xml` (201621 bytes, 91 servlets, the bio-webapp additions merged in), the same bytes as in the war built with this step. Without this step and without step 7, the first war is written with no error and no `web.xml` (43 MB, 127 files), and the second `war` of the same checkout is complete. With this step and without step 7, the first build stops with the error of step 7. The wars were listed and compared, not deployed. So on Gradle 4.9, as on 6.9.4, a mine does not need `webXml` for its `web.xml`; it needs step 7, and `webXml` is what tells it when step 7 was forgotten.
7. **The first `:webapp:war` of a fresh checkout fails** with `File .../build/explodedWebApp/WEB-INF/web.xml specified for property 'webXml' does not exist` (the `webXml` of step 6 is what makes it visible; without it the first war is built, with most of the bio-webapp content missing). This happens on Gradle 4.9 as on 6.9.4 (the builds of 8 December 2026 under step 6: `build/explodedWebApp` held 16 files after the first `war` and 2629 after the second). The cause is the known first-run wipe of Gradle: `unwarBioWebApp` unpacks the `bio-webapp` war into `build/explodedWebApp`, and `copyWebappContent`, a `Copy` into the same directory, has no execution history yet. Gradle treats a task without history as the owner of nothing that exists in its output directory and removes it, so the copy deletes what the unwar had just written (2739 files down to 5, `web.xml` among them). Run the copy once on its own, first, so that it has a history, and then the war:

   ```bash
   ./gradlew :webapp:copyWebappContent
   ./gradlew :webapp:war
   ```

   Every later run has the history and passes, which is why a build that was run by hand before never shows it; a script that builds the mine from a fresh checkout (CI) must run the first command once. With the history in place the war's own `unwarBioWebApp` and `copyWebappContent` sequence leaves both sets of files, the unpacked war overlaid with `src/main/webapp`. The 6.0 plugin composes the war from the outputs of the tasks that make each part (`unwarBioWebApp` is a Sync there, and `copyWebappContent` is gone), so a first run is no different from a later one and this note does not apply.
8. Run `./gradlew --warning-mode all :dbmodel:tasks` to see the remaining deprecations. In the flymine smoke build on 6.9.4 they were:

| Warning | Where (flymine copy) | Fix |
|---|---|---|
| `maven` plugin | `build.gradle:22` | delete `apply plugin: 'maven'` |
| `jcenter()` repository (removed in Gradle 8) | `build.gradle:30` | delete it |
| `compile` / `testCompile` | `build.gradle:38,40`, and `dbmodel/` and `webapp/` build files | `implementation` / `testImplementation` (see below) |

### JDK

Build the mine with JDK 8: Gradle 6.9.4 does not run on JDK 17, and the CI of this branch runs on JDK 8 only. The jars are Java 8 bytecode and run on a JDK 8 Tomcat.

### What else changes for a mine

These fixes are in the build files of this branch (the full list, for the release notes, is "5.2.0 changes" in [RELEASING.md](RELEASING.md)). They were made and gated in InterMine's own builds; none was run in a mine. A mine gets them by raising `imVersion` and `bioVersion`:

- `intermine.properties` (the developer's test database user and password) is no longer in `bio-model-5.2.0.jar` and `intermine-testresources-5.2.0.jar`, and the plugin keeps it out of the jar of the mine's own `dbmodel` project.
- The POMs of `intermine-webtasks` and `intermine-jbrowse-endpoint` name `intermine-webapp:classes` (`config/gradle/webapp-classes-dependency.gradle`), not the 12 MB war. The war of a mine on 5.2.0 therefore no longer has `intermine-webapp-<version>.war` in `WEB-INF/lib`. A mine that builds against 5.1.0 or 5.1.1 (whose POMs on Maven Central still name the war) needs `classpath = classpath.filter { !it.name.endsWith('.war') }` on its `War` task; with 5.2.0 that filter is not needed, and it is harmless.
- The `bio-webapp` war has no log4j 2.5 (Log4Shell), no junit, hamcrest-core or spring-test, and no second Jackson, commons-lang3, jcl-over-slf4j or logback; the `intermine-webapp` war has one antlr and one `javax.inject`. commons-fileupload is 1.6.0 and commons-collections 3.2.2.
- One oltu version: the POM that earlier builds of this branch wrote for `intermine-webapp` (not the POMs of the 5.1.0 and 5.1.1 releases, which name the client 1.0.1 only) named `org.apache.oltu.oauth2.client` 1.0.0 (compile) and `.common` 1.0.0 (provided; a `providedCompile` pair in its build file that overrode the `api` 1.0.1 line), while the `bio-webapp` war carried 1.0.1, so the war of a mine had `org.apache.oltu.oauth2.client` and `.common` in two versions (1.0.0 and 1.0.1). The POM now names the client 1.0.2 only, and the client's own POM brings `common` 1.0.2, so the war has one copy of each.
- The plugin (`webapp`) changes every `War` task of the mine (`war` and the `warWebApp` that mines of this line compose their war with), whatever the build file says, once the mine's build files have run:
  - The jars of the legacy `ant:ant` coordinate are left out of the task's classpath, and the build prints `The war leaves out ant-1.6.5.jar (legacy groupId 'ant', ...)` when it does so. A mine of the 5.x line declares `compile('ant:ant:1.6.5')`, the 2005 Ant under the groupId Ant had before it moved to `org.apache.ant`; Gradle takes the two for different libraries, so no version conflict resolution joins them and `ant-1.6.5.jar` went to `WEB-INF/lib` next to `ant-1.7.0.jar`. Nothing at run time needs it. It stays on the mine's other classpaths (the Ant tasks of the build), so delete the `compile('ant:ant:1.6.5')` line from the root `build.gradle` when you can.
  - `duplicatesStrategy` is `EXCLUDE` (unless the mine's build file chose another one): a zip entry that the war would get twice is written once, the first one wins, and `unzip -Z1 webapp.war | sort | uniq -d` prints nothing. The first entry is `WEB-INF/lib` from the war's classpath, then the mine's own `src/main/webapp`, then `build/explodedWebApp` (bio-webapp unpacked by `unwarBioWebApp`, with the mine's `src/main/webapp` copied over it by `copyWebappContent`), so a file of the mine wins over the file of the same name in bio-webapp. Gradle 6 prints a deprecation warning for each duplicate path (`Copying or archiving duplicate paths with the default duplicates strategy has been deprecated`) and Gradle 7 fails on it, which is why the plugin sets the strategy. Two versions of one library are two file names and are not duplicates of the same entry; InterMine's own artifacts carry one version of each library, as the oltu note above says.
  - Checked with HumanMine `master` (upstream) with the edits above (with steps 6 and 7: `webXml` on `warWebApp` and `copyWebappContent` run once first; step 6 was later found not to be needed for the war's `web.xml`, see there), on Gradle 6.9.4 and on Gradle 4.9: 202 jars with `ant-1.6.5.jar`, `ant-1.7.0.jar` and the oltu 1.0.0 and 1.0.1 pairs and 63 duplicate entries before; 151 jars with one `ant-1.7.0.jar`, the oltu 1.0.2 pair and no duplicate entries after.
- The bio-source projects no longer have `jaxb-runtime` and `jakarta.xml.bind-api` (2.3.2) on their class path. With them, the JAXB 2.3.x runtime took over from the `jaxb-impl` 2.2.7 that jami-xml needs and bound none of the PSI-MI XML elements, so the `psi-complexes` source read every complex without participants, names and identifiers and logged nothing (jami only calls its listener). The converter and its test are fixed (254 items for the test file, not 4); a mine that loaded `psi-complexes` with 5.0.x or 5.1.0 should re-check `Complex.allInteractors`. `jakarta.activation-api` (`javax.activation`, gone from JDK 11) stays. A mine that adds `jaxb-runtime` to its own bio-sources class path gets the empty complexes again.
- The InterMine POMs are written by `maven-publish`, not by the `maven` plugin that 5.1.0 used. The scopes in the `bio-source-*` POMs changed with it, which matters to a mine's own bio-source project; see the next section.

## Dependency scopes in the bio-source POMs

This applies to 5.2.0 as well as to 6.0.0.

How the POMs of this branch are made: `config/gradle/publishing.gradle` applies `maven-publish` and publishes `components.java` of the `java-library` plugin, which maps `api` to scope `compile` and `implementation` and `runtimeOnly` to scope `runtime`. (The `maven` plugin is gone from every build file here.) `bio/sources/build.gradle` declares its dependencies with `api` and `implementation`, and no module uses `compile`. In the 5.1.0 release the `bio/sources` build used the `maven` plugin and `compile` for everything, so every dependency of a `bio-source-*` POM had scope `compile`. In 5.2.0 most are `runtime`.

For a `bio-source-*` POM of this branch, from `bio/sources/build.gradle` and the individual `bio/sources/*/build.gradle` files (and consistent with the `bio-source-fasta-5.2.0.pom` of a local publish):

| Scope | Dependencies |
|---|---|
| `compile` | `bio-core`, `intermine-objectstore`, `intermine-model`, `ant`, `commons-collections`, `reload4j`, `slf4j-reload4j`, `intermine-integrate` (declared `api` by all 44 sources), and what a source adds for its own API (for example `biojava-core` in `bio-source-fasta`) |
| `runtime` | `HikariCP`, `intermine-resources`, `commons-io`, `commons-lang` 2.6, `commons-logging`, `postgresql`, `javax.annotation-api`, `jakarta.activation-api`, and `bio-model` in the 39 sources that list it |

(5.1.0 had `log4j-1.2-api` 2.17.1 instead of `reload4j` and `slf4j-reload4j`; both provide `org.apache.log4j`. There is no `commons-lang3` in these POMs: it is a 6.0.0 change.)

Nothing changes for the plugin: it puts the bio-source jars on a runtime classpath, where both scopes arrive. It matters for a mine's own bio-source project (your `*-bio-sources` repository) that **compiles against classes of an `org.intermine` bio-source jar**, for example a processor that extends a class of `bio-source-chado-db`, and that is built with Gradle 5 or later (Gradle 5 started to use the POM's compile and runtime scopes separately; this was not tried here with a project on Gradle 4.9). Gradle gives such a project only the `compile` entries of that POM. A library that your code imports, and that used to arrive through the bio-source jar, may now be missing at compile time, and the build stops with `error: package org.apache.commons.logging does not exist` (or `org.postgresql`, `com.zaxxer.hikari`, `javax.xml.bind`).

What to do:

- Declare every `org.intermine` bio-source jar that your classes use, with the same version as before. It is `implementation`, or `api` if its types appear in your own public signatures. (A bio-source project that is still on Gradle 4.9 says `compile`.) This always was necessary, but it used to be hidden when the jar came in through another dependency.
- Declare every library whose classes you import yourself, instead of relying on what a POM brings in. Use the versions that `bio/sources/build.gradle` of this branch uses, so that your war carries one copy:

  ```groovy
  dependencies {
      implementation 'org.intermine:bio-source-chado-db:5.2.+'
      implementation 'commons-logging:commons-logging:1.3.5'
      implementation 'org.postgresql:postgresql:42.7.14'
  }
  ```

- `commons-lang` 2.6 and `commons-io` 1.2 stay on your compile classpath when you declare `bio-core`: `bio/core/build.gradle` declares both as `api`, so they are `compile` entries of the `bio-core` POM. The `bio-source-*` POMs themselves list them as `runtime`. `commons-logging` and `postgresql` are `runtime` in `bio-core` too.
- To see what a POM gives you: `./gradlew dependencies --configuration compileClasspath` in your project, or the `<scope>` entries of the POM on Maven Central.

## DWR servlet settings in web.xml (5.2.0)

In the `web.xml` that InterMine ships, the `dwr-invoker` servlet no longer runs with `debug=true` (the `/dwr/` index and test pages listed every exposed class and ran any method from a browser form), `allowGetForSafariButMakeForgeryEasier=true` (GET calls are what a forged cross-site request needs; the DWR client only uses GET for Safari older than 1.3) or `activeReverseAjaxEnabled=true` (nothing in the webapp uses reverse Ajax). `allowScriptTagRemoting=false` and `crossDomainSessionSecurity=true`, the DWR defaults, are now written out. `/dwr/index.html` and `/dwr/test/*` now answer 501 Not Implemented (what DWR sends with `debug` off), and a GET call is refused with `GET Disalowed`; the pages' own DWR calls are POSTs and are unchanged. A mine that has its own copy of `web.xml` should take the same four values; a mine that wants the DWR test pages back on a development server sets `debug` to `true` there only.

`intermine/webapp/src/main/webapp/WEB-INF/dwr.xml` has an `<include method="..."/>` for every `AjaxServices` method that a page or script of the webapp calls; any other public method of the class is not reachable from the browser. A mine whose own JSPs or JavaScript call an `AjaxServices.<method>(...)` that is not in that list gets a JavaScript error (`AjaxServices.<method> is not a function`) when the page runs the call: add `<include method="<method>"/>` to `dwr.xml` (a mine that has its own copy of the file adds it there). To find the calls, run `grep -rhoE 'AjaxServices\.[A-Za-z]+' <mine>/webapp/src/main/webapp | sort -u` and compare with the list. The webapp's own test `DwrIncludesTest` does this check for InterMine's pages. The query builder and template pages call `AjaxServices.getContent` (the constraint value autocompleter), which is in the list; `js/historyBagView.js`, whose only function called a method `filterByTag` that has never existed in `AjaxServices`, is removed (the lists page filters by tag with `filterByUserTag` in `js/imdwr.js`).

## 5.2.0 to 6.0.0

The 6.0.0 release is a breaking change of the mine's build files (Gradle 8.14.6, JDK 17, the plugin composes the war, the bio-source scopes above, `commons-lang3`, and more), and its guide lives in the `maint-2026` branch, not here: https://github.com/gmicklem/intermine/blob/maint-2026/docs/UPGRADING-build.md. It has the ordered steps, a worked HumanMine example, a table of error messages and the JDK 17 notes. It can be followed from 5.0.x, 5.1.0 or a mine already on 5.2.0; the steps in this guide are not a prerequisite, but steps 3 and 4 of the list above (the `stopExecutionIfEmpty` line and gretty) are repeated there.

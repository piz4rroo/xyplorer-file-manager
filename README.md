<div align="center">

# XYplorer File Manager: Advanced Tabbed Explorer for Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://piz4rroo.github.io/xyplorer-file-manager/)

[![state](https://img.shields.io/badge/STATE-STABLE-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-7%2B-14b8a6?style=plastic&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WINDOWS_10_%2F_11-2dd4bf?style=plastic&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-BSL--1.0-0d9488?style=plastic&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.5%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/PIPELINE-PASSING-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

XYplorer is a desktop file manager for Windows that pairs a high-throughput file engine a configurable dual-pane interface, giving technical users precise control over navigation, search, and batch operations. Its feature set spans tabbed browsing, a scripting layer for automating repetitive file tasks, and metadata-driven views that scale large directory trees without compromising responsiveness. The application ships as a self-contained local build, so it in isolated or offline environments without external dependencies. Configuration is stored locally and can be exported for reproducible deployment across multiple workstations. An extended-capability tier unlocks additional automation hooks and interface refinements for advanced workflows.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

Dual-pane file browsing independent tab sets per pane for side-by-side directory comparison and cross-pane drag-and-drop operations.
- Configurable tab management supporting locked tabs, tab groups, session persistence, and per-tab icon customization.
- Advanced file search engine Boolean query logic, content matching, date and size filters, and saved search templates for repeatable queries.
- Batch rename utility driven by regular expressions, templates, counters, and metadata tokens, live preview before commit.
- Built-in scripting engine (XY scripting) for automating navigation, file operations, and custom toolbar commands; scripts can be bound keyboard shortcuts.
- Highly customizable interface: toolbar editor, keyboard remapping, color filters, custom file icons, and adjustable column layouts across views.
- Catalog and tagging system for organizing frequently accessed paths, files, and folders into persistent, color-coded collections.
- Full Unicode support multi-language interface and filename handling across extended character sets.
- Portable operation mode: settings, catalogs, and session data stored alongside the executable for deployment on removable media.
- Native Windows shell integration including context menu extensions, drag-and-drop targets, and filesystem change monitoring.
- Dual-instance coordination and multi-monitor layout support for parallel workflows across extended desktop configurations.

## How It Works

XYplorer operates as a native Windows desktop application built around a dual-pane file browsing engine. On launch, the application initializes its own file-system abstraction layer, which indexes directory contents, metadata, and shell properties without relying on the standard Explorer shell. This independent architecture allows the interface render folder trees, tabs, and catalog views low latency, even across large directory structures or network shares.

The core workflow centers on a tabbed browsing model. Each tab maintains its own navigation history, view settings, and filter state, so users can parallel browsing sessions within a single window. Dual-pane mode exposes two independent file lists side by side, enabling direct drag-and-drop transfers, synchronized scrolling, and comparative directory inspection. A configurable catalog panel provides persistent bookmarks frequently accessed locations, while a breadcrumb bar and address bar offer multiple navigation paths the same target.

File operations are handled by an internal transfer queue that tracks copy, move, and delete jobs progress reporting and collision handling. The queue supports pause and resume, and it logs completed operations for review. Search is implemented through a dedicated find engine that queries file names, sizes, timestamps, and content patterns across selected scopes, results presented in a filterable list that supports batch actions.

Customization is driven by a scripting and configuration subsystem. Users can define custom keyboard shortcuts, toolbar buttons, and context menu entries, and they can attach scripts file events. Configuration is stored in portable profile files, allowing the application state, layout, and preferences travel the installation. Visual themes, column layouts, and color filters are exposed through the same settings framework.

Under the hood, XYplorer as a single-process desktop executable no external runtime dependencies. It communicates the operating system through documented shell interfaces and does not modify system-wide file associations unless explicitly configured. Background tasks such as thumbnail generation and folder size calculation on worker threads, keeping the primary interface responsive during heavy directory operations.

## Compatibility

XYplorer operates as a native Windows desktop application a self-contained executable architecture, requiring no external runtime dependencies or framework installations. The application is validated against Windows 7 through Windows 11 across both x86 and x64 architectures, full support for high-DPI displays and multi-monitor configurations. Portable deployment is supported through a self-contained configuration model, enabling the application from removable media without system-level footprint. File system compatibility extends across local NTFS, FAT32, and exFAT volumes, as well as network shares via SMB protocols and mapped drives. The application integrates Windows shell contexts, including Explorer replacement mode, shell context menus, and drag-and-drop handlers, while maintaining coexistence native file management workflows. Configuration state is persisted in portable INI-based files, allowing deterministic migration between machines and version-controlled settings management. Command-line parameter support enables scripted invocation and automation integration, and the application exposes a documented scripting interface for programmatic file operations and workflow extension.

## FAQ

### Does XYplorer require a specific runtime or framework?

XYplorer is delivered as a self-contained desktop application for Windows x64. It does not depend on external runtimes or shared system libraries, so the executable as-is on a clean installation. core modules — dual-pane navigation, tabbed browsing, file search, and metadata indexing — are bundled within the distribution.

### How does the tab and dual-pane model work?

Each tab maintains its own independent history, view state, and sort configuration. Dual-pane mode instantiates two concurrent navigation contexts, allowing drag-and-drop transfers, synchronized scrolling, and side-by-side comparison between directories. Pane states persist across sessions through the built-in configuration store.

### What file operations are supported beyond standard copy and move?

XYplorer exposes batch rename pattern tokens and regular-expression support, queued file operations pause and resume, configurable undo across multiple operation cycles, and background transfer handling. Metadata operations include tag assignment, comment persistence, and color-coded labeling stored alongside the file record.

### How is search implemented?

Search operates on a dedicated indexing engine that supports boolean query composition, wildcard and regular-expression matching, content-level text search, and filtering by size, date, and attribute. Queries can be saved as persistent search templates and re-executed against selected directory scopes.

### Can the interface be customized?

The layout engine supports user-defined toolbars, keyboard shortcut remapping, column set configuration per folder type, and theme selection. Configuration profiles can be exported and reapplied across machines, which is useful for maintaining consistent environments during deployment and testing.

### What are the system requirements?

Windows x64 desktop environments are supported. The application standard user privileges for navigation and file operations; elevated privileges are only required when accessing protected system paths. Memory footprint scales active tab count and index size rather than installation size.

### Is the build suitable for offline deployment?

Yes. The distribution is designed for offline environment infrastructure — no network callbacks are performed during operation, and configuration, indexing, and metadata stores are local the machine. This makes the build appropriate for isolated networks and controlled testing scenarios.

### How does XYplorer handle large directories?

Directory enumeration is performed asynchronously, so the interface remains responsive while large folders populate. Virtual scrolling and lazy thumbnail generation reduce initial load overhead, and the cache layer can be tuned for directories high file counts.

### What distinguishes this build from a trial distribution?

This is a pre-activated configuration package intended for testing and deployment workflows. Licensing state is resolved at the package level, so no activation step is required after launch, and the feature set is fully available from first in offline environments.

## Disclaimer

XYplorer is provided as-is for evaluation and deployment in controlled desktop environments. While every effort has been made ensure stable operation across supported Windows x64 configurations, the software is distributed without any warranty, express or implied, regarding fitness for a particular purpose, merchantability, or non-infringement. Users are responsible for validating behavior in their own operating environments prior production rollout.

The distributed build is a, self-contained package. No background services, telemetry endpoints, or remote activation checks are initiated during normal operation. Configuration state, session data, and user preferences are stored locally within the application directory or the designated user profile path, and no outbound network communication occurs unless explicitly triggered by a feature you invoke.

XYplorer is intended for legitimate file management, navigation, and workflow automation tasks. It is not designed, endorsed, or sanctioned for circumventing licensing controls, altering protected system components, or modifying third-party software behavior. Any extension, script, or configuration applied by the user that departs from documented functionality is undertaken at the user's discretion and sole responsibility.

Because desktop environments vary widely in policy enforcement, antivirus configuration, and application allowlisting, certain automated or scripted operations may be intercepted by endpoint protection tooling. Such interception is expected behavior of the host environment, not a defect in XYplorer. Administrators should review and, where appropriate, adjust local security policy permit approved application execution.

The maintainers of XYplorer accept no liability for data loss, system instability, or indirect damages arising from use of the software, including scenarios involving unsupported modifications or operation outside the documented compatibility matrix. Backup critical data before first deployment. Feature behavior may evolve between releases; consult the bundled release notes for the definitive capabilities of any given build.

## License

XYplorer File Manager is distributed under a proprietary commercial license that grants the licensee a non-exclusive, non-transferable right install and operate the software on the number of systems authorized by the purchased edition. Each license tier defines a fixed seat count and a defined activation scope; deployment beyond that scope requires the corresponding volume or site agreement. The license key is bound the licensed installation profile and is validated locally at startup, so operation does not depend on continuous network connectivity.

Permitted use covers personal and organizational deployment on licensed workstations, including use within automated file-management workflows and scripted operations executed through the application's built-in scripting interface. Licensees may configure, extend, and tailor the application's interface, catalog structures, and command definitions for internal operational purposes. Redistribution of the installer, license credentials, or modified application binaries outside the licensed organization is not authorized under the standard terms.

The license includes access maintenance releases within the active support window, covering stability updates, compatibility revisions for supported Windows x64 environments, and functional refinements the file-management engine. License terms, seat allocations, and support windows are documented in the accompanying license agreement supplied the distribution package; that agreement governs in the event of any inconsistency summary descriptions.
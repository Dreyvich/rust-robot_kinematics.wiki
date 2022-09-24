Install VSCode's latest version, or update yours. Don't forget to activate the sofware automatic update.

# Extensions
Install Rust extension, OR rust-analyser extension. It is recommanded to use the later one (and deactivate or uninstall the normal Rust extension if already installed).

# Tasks
In the folder .vscode/ of your project (automatically created when using VSCode features such as tasks), create or use a task.json file with folowwing content :
```
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "cargo",
			"command": "build",
			"problemMatcher": [
				"$rustc"
			],
			"group": {
				"kind": "build",
				"isDefault": true
			},
			"label": "rust: cargo build"
		},
		{
			"type": "cargo",
			"command": "fmt",
			"problemMatcher": [
				"$rustc"
			],
			"label": "rust: cargo fmt"
		},
		{
			"type": "cargo",
			"command": "fix",
			"problemMatcher": [
				"$rustc"
			],
			"label": "rust: cargo fix"
		},
		{
			"type": "cargo",
			"command": "doc",
			"problemMatcher": [
				"$rustc"
			],
			"label": "rust: cargo doc"
		},

	]
}
```
This allows VSCode to directly launch specific tasks customised by the user.
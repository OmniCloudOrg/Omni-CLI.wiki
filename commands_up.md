# up (src/commands)

Path: `src/commands/up.rs`

## Table of Contents

* [struct DeployPermissions](#struct-DeployPermissions)
* [async fn deploy_interactive](#async-fn-deploy_interactive)

## Public Items

### struct DeployPermissions

#### Definition

```rust
pub struct DeployPermissions {
    max_file_count: u64,
}
```

### async fn deploy_interactive

#### Definition

```rust
    pub async fn deploy_interactive(&self) -> Result<()> {
        // Get project path
        let project_path: String = Input::with_theme(&self.theme)
            .with_prompt("Enter project path")
            .default(".".into())
            .interact_text()?;
        let project_path = PathBuf::from(project_path);
        let project_path = project_path.canonicalize().context("Failed to canonicalize project path")?;

        // Validate project path
        if !Path::new(&project_path).exists() {
            println!("{}", style("Error: Project path does not exist.").red());
            return Ok(());
        }

        // Environment selection
        let environments = vec!["Development", "Staging", "Production"];
        let env_selection = Select::with_theme(&self.theme)
            .with_prompt("Select deployment environment")
            .items(&environments)
            .default(0)
    // ... function definition continues
    // ... function body
}
```


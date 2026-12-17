# Select and run: fzf select make and package.json commands

1. Install [fzf](https://github.com/junegunn/fzf)
2. Add the following shell function to your `.zshrc`
3. Reload your shell and now you can use `select_and_run` or an optional alias to select which command to run from package.json scripts or makefile

```
select_and_run() {
	# Ensure fzf is installed
	if ! command -v fzf &>/dev/null; then
		echo "Error: fzf is not installed." >&2
		return 1
	fi

	local choices=""
	local pkg_manager="npm"

	# 1. Parse package.json if it exists
	if [[ -f "package.json" ]]; then
		# Detect the preferred package manager
		if [[ -f "pnpm-lock.yaml" ]]; then
			pkg_manager="pnpm"
		elif [[ -f "yarn.lock" ]]; then
			pkg_manager="yarn"
		elif [[ -f "bun.lockb" || -f "bun.lock" ]]; then
			pkg_manager="bun"
		elif command -v jq &>/dev/null; then
			# Fallback to checking packageManager field if jq is available
			local pm_field
			pm_field=$(jq -r '.packageManager // empty' package.json)
			[[ -n "$pm_field" ]] && pkg_manager="${pm_field%%@*}"
		fi

		# Extract scripts (requires jq or node)
		if command -v jq &>/dev/null; then
			choices+=$(jq -r '.scripts | keys[] | "'"$pkg_manager"' run \(.)"' package.json 2>/dev/null)
		elif command -v node &>/dev/null; then
			choices+=$(node -e "
        const pkg = require('./package.json');
        if (pkg.scripts) Object.keys(pkg.scripts).forEach(k => console.log('$pkg_manager run ' + k));
      " 2>/dev/null)
		fi
	fi

	# 2. Parse Makefile if it exists
	if [[ -f "Makefile" || -f "makefile" ]]; then
		local make_file
		[[ -f "Makefile" ]] && make_file="Makefile" || make_file="makefile"

		# Extract standard targets
		local make_targets
		make_targets=$(awk -F: '/^[a-zA-Z0-9_-]+:/ {print "make " $1}' "$make_file" 2>/dev/null)

		if [[ -n "$choices" && -n "$make_targets" ]]; then
			choices+=$'\n'"$make_targets"
		else
			choices+="$make_targets"
		fi
	fi

	# 3. Check if we found any commands
	if [[ -z "$choices" ]]; then
		echo "No package.json scripts or Makefile targets found in this directory."
		return 1
	fi

	# 4. Feed into 100% height fzf
	local selected
	selected=$(echo "$choices" | sort -u | fzf --multi --no-mouse --height 100% --reverse --header "Select commands to stage (Tab to multi-select, Enter to confirm):")

	# Join multiple selections (in selection order) with &&
	if [[ -n "$selected" ]]; then
		selected=$(printf '%s\n' "$selected" | awk 'NR>1{printf " && "} {printf "%s", $0}')
	fi

	# 5. Insert into the shell prompt instead of executing
	if [[ -n "$selected" ]]; then
		if [ -n "$ZSH_VERSION" ]; then
			# Zsh native way: Pushes the string onto the editing buffer stack
			print -z "$selected"
		elif [ -n "$BASH_VERSION" ]; then
			# Bash way: Uses Readline to pre-populate the next prompt input
			read -e -i "$selected" -p "$PS1"
			# If the user presses enter, execute what they left in the buffer
			eval "$REPLY"
		else
			# Fallback for other shells
			echo "Staged command: $selected"
		fi
	fi
}
```


# # Optional alias

```
alias r=select_and_run
```
# Nix Gradle `fetchDeps` Record Text

This is a repo modifying the Nix Gradle `fetchDeps` to add the capability to modify the `--record-text` option of the underlying `mitm-cache` command.

For more info, see <https://github.com/chayleaf/mitm-cache>.

This capability is useful when build systems request pages that change often.

At a glance, I think <https://github.com/NixOS/nixpkgs/pull/501947> would also address this.

## Usage

Specify the `extraRecordTextRegexes` as a list of strings that get appended with a regex "|".

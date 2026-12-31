# redirectBack

> **ColdBox 7.0.0 and later** include [`back()`](https://github.com/ColdBox/coldbox-platform/blob/v7.0.0/system/FrameworkSupertype.cfc#L438-L442), so you no longer need this module for simple redirects back.
> Replace `redirectBack()` with `back()` and uninstall the module. The built-in helper uses the browser's `Referer` header instead of flash storage. If the header is missing, it redirects to `/` by default. Use `back( fallback = "/dashboard" )` to choose another destination.
>
> **ColdBox 8** removed `event.isSES()`, so redirectBack 2.0.2 is incompatible with ColdBox 8.

## Installation

`box install redirectBack`

## Usage

```cfc
// handlers/Main.cfc
component {
	function plainRedirect( event, rc, prc ) {
		redirectBack();
	}

	function redirectWithAdditionalParameters( event, rc, prc ) {
		redirectBack( /* takes anything setNextEvent takes */ );
	}
}
```

Uses the ColdBox's flash storage to store the last request.  If there is no last request, redirects to "" (empty string).

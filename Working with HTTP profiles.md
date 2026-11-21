# HTTP Profiles

HTTP profiles let you send custom request headers when opening network streams or connecting to **Emby**, **Jellyfin**, and **Plex** servers. Use them when a service requires a specific `User-Agent`, `X-Emby-Authorization`, another custom header, or session cookies.

A profile contains one or more URL rules. Each rule defines which request URLs receive its headers.

## 1. Enable HTTP Profiles

1. Open **Settings → General settings**.
2. Turn on **Enable HTTP profiles**.

   ![Enable HTTP profiles in General settings](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/enable-http-profiles.png)

3. Use the gear button beside the HTTP profile selector to open **HTTP profiles**.

   ![Open the HTTP profile editor using the gear button](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/enabled-http-profiles.png)

Turning this setting off stops profile headers from being applied without deleting your saved profiles.

## 2. Create a Profile

1. Select **Add profile**.
2. Enter a **Profile name**, such as `Home proxy`.
3. In the rule's **Applies to** field, enter the host or URL pattern that should receive the headers, such as `https://media.example.com`.
4. Enter a header name and value. Use **Add header** for additional headers in the same rule, or **Import cookies** to load a cookie export in **Netscape cookies.txt format**. See [Add Cookies](#5-add-cookies) for details.
5. Use **Add rule** if the profile needs different headers for another host or path.
6. Select **Save**.

### Example: Reverse Proxy with a Bearer Token

For a reverse proxy that requires a bearer token, create a profile like this:

| Field | Value |
| --- | --- |
| Profile name | `Home proxy` |
| Applies to | `https://media.example.com` |
| Header name | `Authorization` |
| Header value | `Bearer YOUR_TOKEN` |

Replace `YOUR_TOKEN` with the value required by your server. Enter the header name and value in their separate fields; do not include the colon from a raw HTTP header line.

### Example: Emby Server Requiring a Specific Client Name

If your Emby server accepts only clients identifying themselves as `Emby`, configure the `X-Emby-Authorization` header:

| Field | Value |
| --- | --- |
| Profile name | `Emby` |
| Applies to | `all` |
| Header name | `X-Emby-Authorization` |
| Header value | `MediaBrowser Client="Emby", Device="MyDevice", DeviceId="{8875FB63-90DD-4173-AA28-6B883F40BDF3}", Version="1.0.395.0"` |

Replace the example host with your server's address and select this profile for that server. Adjust the client and device values to match your server's requirements.

### Example: YouTube Session Cookies

To supply your YouTube session cookies, create a profile and import a Netscape-format cookie export from your signed-in browser session. Use this profile for videos that require your account's sign-in information.

| Field | Value |
| --- | --- |
| Profile name | `YouTube` |
| Applies to | `*.youtube.com` |
| Cookies | Use **Import cookies** to load your Netscape-format export |

The import creates the `Cookie` header for you. Select this profile when opening the YouTube URL.

![HTTP profile editor with custom rules and headers](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/building-custom-profile.png)

Creating a profile does not automatically select it. Choose where to use it as described below.

## 3. Choose Where to Use the Profile

Profiles can be selected at several levels. The following table lists them from lowest to highest priority:

| Selection | Applies to |
| --- | --- |
| **General settings** | Default for network streams and media providers |
| **Emby / Jellyfin / Plex settings** | Requests for that provider |
| **Individual local server** | Requests for that local server, including sign-in |
| **Network stream / media item** | Playback of that particular item |

The higher-priority selection replaces the lower-priority profile. Headers from different profiles are not combined. If a provider or server has **None** selected, it inherits the next lower level.

**None** clears the selection at that level; inherited headers may still apply. To disable all profile headers, turn off **Enable HTTP profiles**.

### For a Network Stream

1. Open the network-stream dialog and enter the stream URL.
2. Choose a saved profile in the **HTTP profile** selector.
3. Open the stream.

![Select an HTTP profile when opening a network stream](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/networkstream-with-profiles.png)

Plain network streams use the item profile if one is selected; otherwise, they use the General default. The selected profile supplies headers only when one of its rules matches the request. If none matches, the player does not fall back to another profile.

Opening the same URL with a different profile replaces its remembered item profile. Opening it with **None** clears that selection and allows the General default to apply.

### For an Emby, Jellyfin, or Plex Server

Choose a profile in the add-server dialog **before signing in** so its headers can be used for sign-in and subsequent server requests.

**Jellyfin**

![Select an HTTP profile when adding a Jellyfin server](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/local-jellyfin-with-http-profiles.png)

**Emby**

![Select an HTTP profile when adding an Emby server](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/emby-server-with-profiles.png)

**Plex**

![Select an HTTP profile when adding a local Plex server](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/local-plex-with-http-profiles.png)

For an existing server, open its context menu in the file manager and choose **HTTP profile**.

![Change a local server's HTTP profile from its context menu](https://raw.githubusercontent.com/IDimitrovDev/Energy-Media-Player/refs/heads/master/Assets/http-profiles/set-local-server.png)

To use the same profile for all servers of a provider, select it in that provider's settings. A profile selected for an individual server takes priority over the provider default.

## 4. Configure URL Rules

The **Applies to** field determines which request URLs can receive a rule's headers.

| Pattern | Matches |
| --- | --- |
| `all` or `*` | Every HTTP or HTTPS URL |
| `example.com` | That host and its subdomains |
| `example.com:443` | That host on port 443, including the default HTTPS port |
| `https://example.com` | HTTPS requests for that host and its subdomains |
| `example.com/media` | `/media` and paths below it on that host |
| `*.example.com` | Subdomains matching the wildcard |
| `127.0.0.6:14678` | That address on port 14678 |

In wildcard patterns, `*` matches any sequence of characters and `?` matches one character. Hosts are matched separately from paths and query strings.

If several rules match a request, **only the most specific rule supplies headers**. Specifying a scheme, path, or explicit port makes a rule more specific. If rules have equal specificity, the later rule wins. If no rule matches, the profile supplies no headers for that request.

For example, suppose a profile contains:

| Applies to | Headers |
| --- | --- |
| `all` | `User-Agent` = `MyPlayer` |
| `https://media.example.com` | `Authorization` = `Bearer YOUR_TOKEN` |

A request to `https://media.example.com/video.mp4` receives the second rule's `Authorization` header. It does not receive the first rule's `User-Agent` header from the profile. If that request needs both headers, add both to the second rule.

Use narrow host, scheme, and path patterns for private credentials. Avoid `all` for tokens or session cookies for profiles that are set globally.

## 5. Add Cookies

If a service requires session cookies, you can enter a **Cookie** header manually or import a cookie file into a rule.

### Enter a Cookie Header Manually

Use **Add header**, enter `Cookie` as the name, and enter cookie pairs as the value:

```text
session=YOUR_SESSION_VALUE; preference=YOUR_PREFERENCE_VALUE
```

Manually entered cookie pairs rely on the rule's **Applies to** pattern to control where they are sent.

### Import a Cookie File

1. Export the required cookies from your browser in **Netscape cookies.txt format**, using a browser extension that supports this format.
2. Edit the profile and find the rule that should use the cookies.
3. Select **Import cookies** and choose the exported file, such as a `.txt` or `.cookies` file.
4. Select **Save**.

Importing replaces existing `Cookie` header entries in that rule. The imported data retains the cookies' domain, subdomain, path, secure, and expiry attributes. Only valid, unexpired cookies matching the request URL are sent; secure cookies are sent over HTTPS only. The request must also match the profile rule.

If the import reports no valid cookies, check that the file uses Netscape format and contains unexpired cookies. Import a fresh export when the service's session expires.

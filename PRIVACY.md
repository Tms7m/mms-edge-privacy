# Privacy policy for MMS Managed Tab Domains

Publisher: alqershi
Privacy contact: rgcj@hotmail.com

On a managed test device, an authorized MMS supervisor can request a snapshot of the web tabs open in the managed Microsoft Edge profile. The extension reads HTTP and HTTPS tab addresses, extracts each hostname, and indicates which tab is active in the focused browser window. A hostname can be a domain name or a literal IP address. The extension excludes InPrivate windows.

The extension sends the hostnames and active-tab indicators to the locally installed MMS Student application through Edge native messaging. MMS Student returns the result to the requesting MMS supervisor for display for that device. Page contents, titles, URL paths, query strings, and form entries are excluded from the report.

## Retention and access

The extension does not retain browsing data. Open-tab hostnames and active-tab indicators are processed in memory for the current request and displayed only to the pilot administrator, alqershi. MMS clears the displayed report when its window closes. Neither the extension nor the MMS request audit log stores the reported hostnames or active-tab indicators.

MMS separately logs administrative metadata about the request, including the operator, device, time, and outcome. Only the pilot administrator has access to these records. The administrator is responsible for deleting pilot audit records within 30 days of creation. For privacy questions or requests for access or earlier deletion, email rgcj@hotmail.com.
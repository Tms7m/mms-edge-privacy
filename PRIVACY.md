# Privacy policy for MMS Managed Tab Domains

Publisher: alqershi
Privacy contact: rgcj@hotmail.com

On a managed test device, an authorized MMS supervisor can request a snapshot of the web tabs open in the managed Microsoft Edge profile. The extension reads HTTP and HTTPS tab addresses, extracts each hostname, and indicates which tab is active in the focused browser window. A hostname can be a domain name or a literal IP address. The extension excludes InPrivate windows.

The extension sends the hostnames and active-tab indicators to the locally installed MMS Student application through Edge native messaging. MMS Student returns the result to the requesting MMS supervisor for display for that device. Page contents, titles, URL paths, query strings, and form entries are excluded from the report.

The extension processes each snapshot in memory and does not keep a browsing history. The MMS supervisor audit log records the request and its outcome. For privacy questions or requests about records associated with your device, contact the publisher using the address above.

For this pilot, only the administrator, alqershi, has access to the reported domains and the administrative audit records. Live tab snapshots are processed on demand. The administrator is responsible for deleting pilot audit records within 30 days of creation. To request access or earlier deletion, email rgcj@hotmail.com and identify the test device and the approximate date of the request.

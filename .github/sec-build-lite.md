```yaml





├ [5]  ╭ Target         : usr/bin/docker-compose 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-128085 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-q7gw-24fr-5p69
│                        │     │                  
│                        │     ├ PkgID           : go.opentelemetry.io/otel/sdk@v1.46.0 
│                        │     ├ PkgName         : go.opentelemetry.io/otel/sdk 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/sdk@v1.46.0 
│                        │     │                  ╰ UID : d75346a028248263 
│                        │     ├ InstalledVersion: v1.46.0 
│                        │     ├ FixedVersion    : 1.47.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:6faff1bf79ddf10433217bdbccae2591d4a4b09953b612aca114f
│                        │     │                   a17033b996e 
│                        │     ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │     │                   go.opentelemetry.io/otel/sdk/log:
│                        │     │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │     │                   Service via attribute truncation bypass using Unicode
│                        │     │                   replacement characters 
│                        │     ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │     │                   From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │     │                   version 1.35.0 until version 1.47.0, the
│                        │     │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │     │                   truncation paths in sdk/internal/attrnorm,
│                        │     │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │     │                   valid U+FFFD replacement characters. This is a distinct
│                        │     │                   incomplete-fix defect in the replacement truncation code
│                        │     │                   introduced by the remediation for CVE-2026-81869. Values
│                        │     │                   composed of or dominated by those characters can therefore
│                        │     │                   exceed the configured character and memory bound in span,
│                        │     │                   log-record, and auto-instrumentation trace attributes.
│                        │     │                   Attacker-controlled telemetry attributes can increase
│                        │     │                   retained memory and pipeline pressure, while confidentiality
│                        │     │                    and integrity are not affected. This issue is fixed in
│                        │     │                   version 1.47.0. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-135
│                        │     │                  CWE-770
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ ghsa  : 2 
│                        │     │                  ╰ redhat: 2 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                  │        │           /A:L 
│                        │     │                  │        ╰ V3Score : 5.3 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:L 
│                        │     │                           ╰ V3Score : 5.3 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-128085       
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-128085              
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/commit/017
│                        │     │                  b08c7f1018b619991aaf6b2299d4beb9da1d3                        
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/log/v1.47.0                                           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/v1.47.0                                               
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/trace/v1.47.0                                             
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/security/a
│                        │     │                  dvisories/GHSA-q7gw-24fr-5p69                                
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │     ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [1] ╭ VulnerabilityID : CVE-2026-128085 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-q7gw-24fr-5p69
│                        │     │                  
│                        │     ├ PkgID           : go.opentelemetry.io/otel/trace@v1.46.0 
│                        │     ├ PkgName         : go.opentelemetry.io/otel/trace 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/trace@v1.46.0 
│                        │     │                  ╰ UID : 50f9169b981e1950 
│                        │     ├ InstalledVersion: v1.46.0 
│                        │     ├ FixedVersion    : 1.47.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:0c5964edd228b1b6871fabb7545c85b37c9aa629bffd57c81d464
│                        │     │                   10eff2e58c0 
│                        │     ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │     │                   go.opentelemetry.io/otel/sdk/log:
│                        │     │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │     │                   Service via attribute truncation bypass using Unicode
│                        │     │                   replacement characters 
│                        │     ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │     │                   From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │     │                   version 1.35.0 until version 1.47.0, the
│                        │     │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │     │                   truncation paths in sdk/internal/attrnorm,
│                        │     │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │     │                   valid U+FFFD replacement characters. This is a distinct
│                        │     │                   incomplete-fix defect in the replacement truncation code
│                        │     │                   introduced by the remediation for CVE-2026-81869. Values
│                        │     │                   composed of or dominated by those characters can therefore
│                        │     │                   exceed the configured character and memory bound in span,
│                        │     │                   log-record, and auto-instrumentation trace attributes.
│                        │     │                   Attacker-controlled telemetry attributes can increase
│                        │     │                   retained memory and pipeline pressure, while confidentiality
│                        │     │                    and integrity are not affected. This issue is fixed in
│                        │     │                   version 1.47.0. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-135
│                        │     │                  CWE-770
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ ghsa  : 2 
│                        │     │                  ╰ redhat: 2 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                  │        │           /A:L 
│                        │     │                  │        ╰ V3Score : 5.3 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:L 
│                        │     │                           ╰ V3Score : 5.3 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-128085       
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-128085              
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/commit/017
│                        │     │                  b08c7f1018b619991aaf6b2299d4beb9da1d3                        
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/log/v1.47.0                                           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/v1.47.0                                               
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/trace/v1.47.0                                             
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/security/a
│                        │     │                  dvisories/GHSA-q7gw-24fr-5p69                                
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │     ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [2] ╭ VulnerabilityID : GO-2026-5932 
│                        │     ├ PkgID           : golang.org/x/crypto@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/crypto 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.57.0 
│                        │     │                  ╰ UID : ef3e97af4f172a0c 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.58.1-0.20261009181718-2f1f834330b2 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:d78122b617408c9261ccd22f0849700e08f6b32b61cd23e2a8a0b
│                        │     │                   11401f528a2 
│                        │     ├ Title           : The golang.org/x/crypto/openpgp package is unmaintained,
│                        │     │                   unsafe by design, and has known security issues 
│                        │     ├ Description     : The golang.org/x/crypto/openpgp package is unsafe by design,
│                        │     │                    has numerous known security issues, is not maintained, and
│                        │     │                   should not be used.
│                        │     │                   
│                        │     │                   If you are required to interoperate with OpenPGP systems and
│                        │     │                    need a maintained package, consider
│                        │     │                   github.com/ProtonMail/go-crypto/openpgp which is a
│                        │     │                   maintained fork that aims to be a drop-in replacement for
│                        │     │                   this package. 
│                        │     ├ Severity        : UNKNOWN 
│                        │     ╰ References                                           
│                        │                        ────────────────────────────────────
│                        │                        https://go.dev/issue/44226          
│                        │                        https://go.dev/issue/81227          
│                        │                        https://pkg.go.dev/vuln/GO-2026-5932
│                        │                        
│                        ├ [3] ╭ VulnerabilityID : CVE-2026-78661 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6860
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.60.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.60.0 
│                        │     │                  ╰ UID : 53cd1aea786d1569 
│                        │     ├ InstalledVersion: v0.60.0 
│                        │     ├ FixedVersion    : 0.62.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78661 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:c4b01aa8884f16e919a415ed8381a46dfe9c96f5b3e2db10cd2d0
│                        │     │                   30d7b862042 
│                        │     ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Denial of
│                        │     │                   Service via crafted HTML input 
│                        │     ├ Description     : When coalescing adjacent text nodes in addText and
│                        │     │                   fosterParent, appending to an existing TextNode's Data via
│                        │     │                   string concatenation (n.Data += text) reallocated and copied
│                        │     │                    the accumulated string on every token. Inputs containing
│                        │     │                   many short text runs separated by ignored end tags (such as
│                        │     │                   "a</x>") caused O(n^2) allocations and byte copies.
│                        │     │                   Accumulate coalesced text in per-node byte slices during
│                        │     │                   parsing and materialize Data strings once at the end of
│                        │     │                   parse. 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-407
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 3 
│                        │     │                  ├ azure : 2 
│                        │     │                  ╰ redhat: 3 
│                        │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 7.5 
│                        │     ├ References                                                                
│                        │     │                  ─────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78661    
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78661           
│                        │     │                  https://go.dev/cl/849365                                 
│                        │     │                  https://go.dev/issue/82224                               
│                        │     │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78661          
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6860                     
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78661          
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-27T22:18:05.93Z 
│                        │     ╰ LastModifiedDate: 2026-11-04T17:17:37.673Z 
│                        ╰ [4] ╭ VulnerabilityID : CVE-2026-97045 
│                              ├ VendorIDs                    
│                              │                  ────────────
│                              │                  GO-2026-6866
│                              │                  
│                              ├ PkgID           : golang.org/x/net@v0.60.0 
│                              ├ PkgName         : golang.org/x/net 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.60.0 
│                              │                  ╰ UID : 53cd1aea786d1569 
│                              ├ InstalledVersion: v0.60.0 
│                              ├ FixedVersion    : 0.62.0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97045 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:58adbbb3095edb3748531b8ef7d78ecf77652d944cd8d8d776f37
│                              │                   305878b7314 
│                              ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Cross-Site
│                              │                   Scripting via improper namespace handling during HTML
│                              │                   rendering 
│                              ├ Description     : In childTextNodesAreLiteral, walking up the tree previously
│                              │                   stopped at the nearest foreign ancestor once an HTML
│                              │                   integration point was found. However, that integration point
│                              │                    may itself be a descendant of an element that was
│                              │                   foster-parented into a foreign namespace (such as <mglyph>
│                              │                   or <malignmark> fostered under <mtext>), causing a parser to
│                              │                    resolve the subtree in a different foreign namespace upon
│                              │                   re-parsing the rendered output. Continue walking the full
│                              │                   ancestor chain and verify that every transition from a
│                              │                   non-empty namespace occurs at an HTML integration point
│                              │                   before emitting literal text. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                 
│                              │                  ──────
│                              │                  CWE-79
│                              │                  
│                              ├ VendorSeverity   ╭ amazon: 3 
│                              │                  ├ azure : 2 
│                              │                  ╰ redhat: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 6.1 
│                              ├ References                                                                
│                              │                  ─────────────────────────────────────────────────────────
│                              │                  https://access.redhat.com/security/cve/CVE-2026-97045    
│                              │                  https://advisory.echohq.com/cve/CVE-2026-97045           
│                              │                  https://go.dev/cl/855121                                 
│                              │                  https://go.dev/issue/82622                               
│                              │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97045          
│                              │                  https://pkg.go.dev/vuln/GO-2026-6866                     
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-97045          
│                              │                  
│                              ├ PublishedDate   : 2026-10-27T22:19:22.613Z 
│                              ╰ LastModifiedDate: 2026-11-04T17:17:38.33Z 
├ [6]  ╭ Target  : usr/bin/docker-proxy 
│      ├ Class   : lang-pkgs 
│      ├ Type    : gobinary 
│      ╰ Packages 
├ [7]  ╭ Target         : usr/bin/dockerd 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-85747 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-685w-q87j-wqw3
│                        │     │                  
│                        │     ├ PkgID           : github.com/docker/distribution@v2.8.3+incompatible 
│                        │     ├ PkgName         : github.com/docker/distribution 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/distribution@v2.8.3%2Bin
│                        │     │                  │       compatible 
│                        │     │                  ╰ UID : 8e737ebdd1d3d713 
│                        │     ├ InstalledVersion: v2.8.3+incompatible 
│                        │     ├ Status          : affected 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-85747 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:3b7895b3a146c3dfe0b69c021df2b7dde6db5b74faf3094c64cb4
│                        │     │                   45235278c35 
│                        │     ├ Title           : github.com/distribution/distribution: distribution:
│                        │     │                   Arbitrary container manifest substitution via missing digest
│                        │     │                    verification 
│                        │     ├ Description     : Distribution is a toolkit to pack, ship, store, and deliver
│                        │     │                   container content. Prior to 3.1.2,
│                        │     │                   registry/client.(*manifests).Get() reads a manifest returned
│                        │     │                    for a digest-pinned request and passes it to
│                        │     │                   distribution.UnmarshalManifest without hashing the body
│                        │     │                   against the requested digest, allowing a malicious or
│                        │     │                   intercepted registry response to substitute attacker-chosen
│                        │     │                   manifest content even when Docker-Content-Digest claims the
│                        │     │                   requested value. The bundled pull-through proxy in
│                        │     │                   registry/proxy/proxymanifeststore.go can cache and re-serve
│                        │     │                   the substituted manifest. This issue is fixed in version
│                        │     │                   3.1.2. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-354
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ bitnami: 2 
│                        │     │                  ├ ghsa   : 2 
│                        │     │                  ╰ redhat : 2 
│                        │     ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:N/I:
│                        │     │                  │         │           H/A:N 
│                        │     │                  │         ╰ V3Score : 6.8 
│                        │     │                  ├ ghsa    ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:N/I:
│                        │     │                  │         │           H/A:N 
│                        │     │                  │         ╰ V3Score : 6.8 
│                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:N/I:
│                        │     │                            │           H/A:N 
│                        │     │                            ╰ V3Score : 6.8 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-85747        
│                        │     │                  https://github.com/distribution/distribution                 
│                        │     │                  https://github.com/distribution/distribution/commit/8f91c26c8
│                        │     │                  888a95a36c2357a6e30bc15d4dd76d3                              
│                        │     │                  https://github.com/distribution/distribution/commit/960439b09
│                        │     │                  f342cdeb8f1c0e18e8c7349bdcfbf80                              
│                        │     │                  https://github.com/distribution/distribution/releases/tag/v3.
│                        │     │                  1.2                                                          
│                        │     │                  https://github.com/distribution/distribution/security/advisor
│                        │     │                  ies/GHSA-685w-q87j-wqw3                                      
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-85747              
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-85747              
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-13T19:21:02.1Z 
│                        │     ╰ LastModifiedDate: 2026-10-18T14:16:56.91Z 
│                        ╰ [1] ╭ VulnerabilityID : GO-2026-5932 
│                              ├ PkgID           : golang.org/x/crypto@v0.58.0 
│                              ├ PkgName         : golang.org/x/crypto 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.58.0 
│                              │                  ╰ UID : c561f0ab247a370f 
│                              ├ InstalledVersion: v0.58.0 
│                              ├ FixedVersion    : 0.58.1-0.20261009181718-2f1f834330b2 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:250900e38e2a3322ea61e608d44d208f19a767465f8d35c5faa1b
│                              │                   b4e24167d8f 
│                              ├ Title           : The golang.org/x/crypto/openpgp package is unmaintained,
│                              │                   unsafe by design, and has known security issues 
│                              ├ Description     : The golang.org/x/crypto/openpgp package is unsafe by design,
│                              │                    has numerous known security issues, is not maintained, and
│                              │                   should not be used.
│                              │                   
│                              │                   If you are required to interoperate with OpenPGP systems and
│                              │                    need a maintained package, consider
│                              │                   github.com/ProtonMail/go-crypto/openpgp which is a
│                              │                   maintained fork that aims to be a drop-in replacement for
│                              │                   this package. 
│                              ├ Severity        : UNKNOWN 
│                              ╰ References                                           
│                                                 ────────────────────────────────────
│                                                 https://go.dev/issue/44226          
│                                                 https://go.dev/issue/81227          
│                                                 https://pkg.go.dev/vuln/GO-2026-5932
│                                                 
├ [8]  ╭ Target         : usr/bin/helm 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : GO-2026-5932 
│                              ├ PkgID           : golang.org/x/crypto@v0.58.0 
│                              ├ PkgName         : golang.org/x/crypto 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.58.0 
│                              │                  ╰ UID : 8ae8e74d53874eb1 
│                              ├ InstalledVersion: v0.58.0 
│                              ├ FixedVersion    : 0.58.1-0.20261009181718-2f1f834330b2 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:a2f89d66235cf3a6a76057b1acaf63416c2bead0815ef4f34003c
│                              │                   e4049905205 
│                              ├ Title           : The golang.org/x/crypto/openpgp package is unmaintained,
│                              │                   unsafe by design, and has known security issues 
│                              ├ Description     : The golang.org/x/crypto/openpgp package is unsafe by design,
│                              │                    has numerous known security issues, is not maintained, and
│                              │                   should not be used.
│                              │                   
│                              │                   If you are required to interoperate with OpenPGP systems and
│                              │                    need a maintained package, consider
│                              │                   github.com/ProtonMail/go-crypto/openpgp which is a
│                              │                   maintained fork that aims to be a drop-in replacement for
│                              │                   this package. 
│                              ├ Severity        : UNKNOWN 
│                              ╰ References                                           
│                                                 ────────────────────────────────────
│                                                 https://go.dev/issue/44226          
│                                                 https://go.dev/issue/81227          
│                                                 https://pkg.go.dev/vuln/GO-2026-5932
│                                                 
├ [9]  ╭ Target         : usr/bin/kubectl 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-128085 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-q7gw-24fr-5p69
│                        │     │                  
│                        │     ├ PkgID           : go.opentelemetry.io/otel/trace@v1.44.0 
│                        │     ├ PkgName         : go.opentelemetry.io/otel/trace 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/trace@v1.44.0 
│                        │     │                  ╰ UID : 313500d81870dc6a 
│                        │     ├ InstalledVersion: v1.44.0 
│                        │     ├ FixedVersion    : 1.47.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:b600956f68a5cbca3ca74b1379a2a39bd2ca69976805d5ad03ee8
│                        │     │                   217d60f7dcb 
│                        │     ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │     │                   go.opentelemetry.io/otel/sdk/log:
│                        │     │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │     │                   Service via attribute truncation bypass using Unicode
│                        │     │                   replacement characters 
│                        │     ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │     │                   From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │     │                   version 1.35.0 until version 1.47.0, the
│                        │     │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │     │                   truncation paths in sdk/internal/attrnorm,
│                        │     │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │     │                   valid U+FFFD replacement characters. This is a distinct
│                        │     │                   incomplete-fix defect in the replacement truncation code
│                        │     │                   introduced by the remediation for CVE-2026-81869. Values
│                        │     │                   composed of or dominated by those characters can therefore
│                        │     │                   exceed the configured character and memory bound in span,
│                        │     │                   log-record, and auto-instrumentation trace attributes.
│                        │     │                   Attacker-controlled telemetry attributes can increase
│                        │     │                   retained memory and pipeline pressure, while confidentiality
│                        │     │                    and integrity are not affected. This issue is fixed in
│                        │     │                   version 1.47.0. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-135
│                        │     │                  CWE-770
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ ghsa  : 2 
│                        │     │                  ╰ redhat: 2 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                  │        │           /A:L 
│                        │     │                  │        ╰ V3Score : 5.3 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:L 
│                        │     │                           ╰ V3Score : 5.3 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-128085       
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-128085              
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/commit/017
│                        │     │                  b08c7f1018b619991aaf6b2299d4beb9da1d3                        
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/log/v1.47.0                                           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/v1.47.0                                               
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/trace/v1.47.0                                             
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/security/a
│                        │     │                  dvisories/GHSA-q7gw-24fr-5p69                                
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │     ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [1] ╭ VulnerabilityID : CVE-2026-78661 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6860
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.57.0 
│                        │     │                  ╰ UID : a1ff89bcf13d7003 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.62.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78661 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:a87225796f1b6939f0df5ce3be41929c0710e8fe05eb100366d4f
│                        │     │                   08b6c0ab81d 
│                        │     ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Denial of
│                        │     │                   Service via crafted HTML input 
│                        │     ├ Description     : When coalescing adjacent text nodes in addText and
│                        │     │                   fosterParent, appending to an existing TextNode's Data via
│                        │     │                   string concatenation (n.Data += text) reallocated and copied
│                        │     │                    the accumulated string on every token. Inputs containing
│                        │     │                   many short text runs separated by ignored end tags (such as
│                        │     │                   "a</x>") caused O(n^2) allocations and byte copies.
│                        │     │                   Accumulate coalesced text in per-node byte slices during
│                        │     │                   parsing and materialize Data strings once at the end of
│                        │     │                   parse. 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-407
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 3 
│                        │     │                  ├ azure : 2 
│                        │     │                  ╰ redhat: 3 
│                        │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 7.5 
│                        │     ├ References                                                                
│                        │     │                  ─────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78661    
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78661           
│                        │     │                  https://go.dev/cl/849365                                 
│                        │     │                  https://go.dev/issue/82224                               
│                        │     │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78661          
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6860                     
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78661          
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-27T22:18:05.93Z 
│                        │     ╰ LastModifiedDate: 2026-11-04T17:17:37.673Z 
│                        ├ [2] ╭ VulnerabilityID : CVE-2026-78669 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6611
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.57.0 
│                        │     │                  ╰ UID : a1ff89bcf13d7003 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.60.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78669 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:79ce199b400b02c88e385e8413b8b9cf4c247a98aa09674d78ad2
│                        │     │                   aa44db6acf8 
│                        │     ├ Title           : net/http: net/http/internal/http2: golang.org/x/net/http2:
│                        │     │                   net/http: Denial of Service via excessive HTTP/2 SETTINGS
│                        │     │                   frames 
│                        │     ├ Description     : A malicious HTTP/2 peer can cause excessive CPU consumption
│                        │     │                   in the client or server by opening a large number of streams
│                        │     │                    and then sending many small SETTINGS frames containing
│                        │     │                   SETTINGS_INITIAL_WINDOW_SIZE values. 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-405
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ alma       : 3 
│                        │     │                  ├ amazon     : 3 
│                        │     │                  ├ azure      : 3 
│                        │     │                  ├ bitnami    : 3 
│                        │     │                  ├ oracle-oval: 3 
│                        │     │                  ├ redhat     : 3 
│                        │     │                  ├ rocky      : 3 
│                        │     │                  ╰ ubuntu     : 2 
│                        │     ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                  │         │           N/A:H 
│                        │     │                  │         ╰ V3Score : 7.5 
│                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                            │           N/A:H 
│                        │     │                            ╰ V3Score : 7.5 
│                        │     ├ References                                                                     
│                        │     │                  ──────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:88189              
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:98479              
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78669         
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78669                
│                        │     │                  https://bugzilla.redhat.com/2548336                           
│                        │     │                  https://bugzilla.redhat.com/2548344                           
│                        │     │                  https://bugzilla.redhat.com/2556068                           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │     │                  https://errata.almalinux.org/8/ALSA-2026-88189.html           
│                        │     │                  https://errata.rockylinux.org/RLSA-2026:98479                 
│                        │     │                  https://github.com/golang/go/issues/81742                     
│                        │     │                  https://go.dev/cl/847186                                      
│                        │     │                  https://go.dev/cl/847308                                      
│                        │     │                  https://go.dev/issue/81742                                    
│                        │     │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │     │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │     │                  https://linux.oracle.com/cve/CVE-2026-78669.html              
│                        │     │                  https://linux.oracle.com/errata/ELSA-2026-98617.html          
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78669               
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6611                          
│                        │     │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78669               
│                        │     │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-08T23:17:04.01Z 
│                        │     ╰ LastModifiedDate: 2026-10-09T17:16:49.857Z 
│                        ├ [3] ╭ VulnerabilityID : CVE-2026-78659 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6603
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.57.0 
│                        │     │                  ╰ UID : a1ff89bcf13d7003 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.60.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78659 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:02d0efdae3fb7caf80ce4b0de207fadbafa2bf8ce25b67d659272
│                        │     │                   f527bb140df 
│                        │     ├ Title           : net/http: golang.org/x/net/http2: golang: net/http: Denial
│                        │     │                   of Service via HTTP/2 trailer header memory exhaustion 
│                        │     ├ Description     : When "Trailer" headers are sent by a client, the HTTP server
│                        │     │                    internally uses the header values to populate the
│                        │     │                   Request.Trailer map passed to the server handler. Because
│                        │     │                   Request.Trailer is a map, each entry incurs memory overhead.
│                        │     │                    For HTTP/2 servers, a malicious client can exploit this by
│                        │     │                   sending a "Trailer" header that declares a large number of
│                        │     │                   fields, causing the server to allocate a disproportionate
│                        │     │                   amount of memory while bypassing Server.MaxHeaderValueCount
│                        │     │                   and Server.MaxHeaderBytes limits. This exploit is not
│                        │     │                   applicable for HTTP/1 servers, which do not support
│                        │     │                   multiplexing a large number of requests over one TCP
│                        │     │                   connection, and whose Server.MaxHeaderBytes are calculated
│                        │     │                   differently. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-405
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ alma       : 3 
│                        │     │                  ├ amazon     : 3 
│                        │     │                  ├ azure      : 3 
│                        │     │                  ├ bitnami    : 3 
│                        │     │                  ├ oracle-oval: 2 
│                        │     │                  ├ redhat     : 2 
│                        │     │                  ├ rocky      : 3 
│                        │     │                  ╰ ubuntu     : 2 
│                        │     ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                  │         │           N/A:H 
│                        │     │                  │         ╰ V3Score : 7.5 
│                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                            │           N/A:H 
│                        │     │                            ╰ V3Score : 7.5 
│                        │     ├ References                                                                     
│                        │     │                  ──────────────────────────────────────────────────────────────
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78659         
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78659                
│                        │     │                  https://bugzilla.redhat.com/2548334                           
│                        │     │                  https://bugzilla.redhat.com/2548336                           
│                        │     │                  https://bugzilla.redhat.com/2548344                           
│                        │     │                  https://bugzilla.redhat.com/2556068                           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │     │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │     │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │     │                  https://github.com/golang/go/issues/81857                     
│                        │     │                  https://go.dev/cl/847185                                      
│                        │     │                  https://go.dev/cl/847314                                      
│                        │     │                  https://go.dev/issue/81857                                    
│                        │     │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │     │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │     │                  https://linux.oracle.com/cve/CVE-2026-78659.html              
│                        │     │                  https://linux.oracle.com/errata/ELSA-2026-104779.html         
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78659               
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6603                          
│                        │     │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78659               
│                        │     │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-08T23:17:03.27Z 
│                        │     ╰ LastModifiedDate: 2026-10-09T16:35:35.9Z 
│                        ├ [4] ╭ VulnerabilityID : CVE-2026-78660 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6610
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.57.0 
│                        │     │                  ╰ UID : a1ff89bcf13d7003 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.60.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78660 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:d7ab6b2d68f6d4acfb9397f9348cbf8d9d1462ab5496ecf092b43
│                        │     │                   136db5bbdf6 
│                        │     ├ Title           : net/http: golang: golang.org/x/net/http2: net/http: HTTP
│                        │     │                   response smuggling via malformed HTTP/2 framing headers 
│                        │     ├ Description     : Historically, we have been rather lax about malformed
│                        │     │                   framing-related headers in our HTTP/2 implementation, as
│                        │     │                   they cannot interfere with HTTP/2 framing. However, this
│                        │     │                   makes it possible for our HTTP/2 implementation to forward
│                        │     │                   responses containing such headers to an HTTP/1 client when
│                        │     │                   acting as a reverse proxy. If the HTTP/1 client also does
│                        │     │                   not behave strictly enough, this can result in response
│                        │     │                   smuggling. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-444
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ alma       : 3 
│                        │     │                  ├ amazon     : 3 
│                        │     │                  ├ azure      : 3 
│                        │     │                  ├ bitnami    : 3 
│                        │     │                  ├ oracle-oval: 2 
│                        │     │                  ├ photon     : 3 
│                        │     │                  ├ redhat     : 2 
│                        │     │                  ├ rocky      : 3 
│                        │     │                  ╰ ubuntu     : 2 
│                        │     ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                  │         │           H/A:N 
│                        │     │                  │         ╰ V3Score : 7.5 
│                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                            │           H/A:N 
│                        │     │                            ╰ V3Score : 7.5 
│                        │     ├ References                                                                     
│                        │     │                  ──────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78660         
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78660                
│                        │     │                  https://bugzilla.redhat.com/2548334                           
│                        │     │                  https://bugzilla.redhat.com/2548336                           
│                        │     │                  https://bugzilla.redhat.com/2548344                           
│                        │     │                  https://bugzilla.redhat.com/2556068                           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │     │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │     │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │     │                  https://github.com/golang/go/issues/81115                     
│                        │     │                  https://go.dev/cl/835145                                      
│                        │     │                  https://go.dev/cl/836385                                      
│                        │     │                  https://go.dev/issue/81115                                    
│                        │     │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │     │                  https://linux.oracle.com/cve/CVE-2026-78660.html              
│                        │     │                  https://linux.oracle.com/errata/ELSA-2026-103499.html         
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78660               
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6610                          
│                        │     │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78660               
│                        │     │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-08T23:17:03.51Z 
│                        │     ╰ LastModifiedDate: 2026-10-09T17:16:49.243Z 
│                        ├ [5] ╭ VulnerabilityID : CVE-2026-78663 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6612
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.57.0 
│                        │     │                  ╰ UID : a1ff89bcf13d7003 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.60.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78663 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:2a5e52330a67b2a6e31ee699d44fbd8de99f51a6a975e03e00b7d
│                        │     │                   914313f69d9 
│                        │     ├ Title           : net/http: net/http/internal/http2: golang:
│                        │     │                   golang.org/x/net/http2: golang: flow control limit bypass
│                        │     │                   via double refund in HTTP/2 server 
│                        │     ├ Description     : The HTTP/2 server can refund connection-level flow control
│                        │     │                   twice for the same data: Once when a client resets a stream
│                        │     │                   (refunding data for any sent-but-unread portion of the
│                        │     │                   stream), and again when a request handler reads the buffered
│                        │     │                    data. A malicious client can exploit this to bypass the
│                        │     │                   configured connection-level flow control limit
│                        │     │                   (MaxReceiveBufferPerConnection). Total buffered data is
│                        │     │                   still limited by the concurrent stream limit and
│                        │     │                   stream-level flow control. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-675
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ alma   : 3 
│                        │     │                  ├ amazon : 2 
│                        │     │                  ├ azure  : 3 
│                        │     │                  ├ bitnami: 4 
│                        │     │                  ├ redhat : 2 
│                        │     │                  ├ rocky  : 3 
│                        │     │                  ╰ ubuntu : 2 
│                        │     ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                  │         │           H/A:H 
│                        │     │                  │         ╰ V3Score : 9.1 
│                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                            │           N/A:L 
│                        │     │                            ╰ V3Score : 5.3 
│                        │     ├ References                                                                     
│                        │     │                  ──────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78663         
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78663                
│                        │     │                  https://bugzilla.redhat.com/2548334                           
│                        │     │                  https://bugzilla.redhat.com/2548336                           
│                        │     │                  https://bugzilla.redhat.com/2548344                           
│                        │     │                  https://bugzilla.redhat.com/2556068                           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │     │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │     │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │     │                  https://github.com/golang/go/issues/81743                     
│                        │     │                  https://go.dev/cl/847187                                      
│                        │     │                  https://go.dev/cl/847310                                      
│                        │     │                  https://go.dev/issue/81743                                    
│                        │     │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │     │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78663               
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6612                          
│                        │     │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78663               
│                        │     │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-08T23:17:03.647Z 
│                        │     ╰ LastModifiedDate: 2026-10-09T17:16:49.42Z 
│                        ├ [6] ╭ VulnerabilityID : CVE-2026-97032 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6617
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.57.0 
│                        │     │                  ╰ UID : a1ff89bcf13d7003 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.60.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97032 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:8283782d11bf0e2ade7928909657bf044a5d500b7890b77db7d0a
│                        │     │                   7cfc64bdbac 
│                        │     ├ Title           : net/http: net/http/internal/http2: golang:
│                        │     │                   golang.org/x/net/http2: net/http: Denial of Service via
│                        │     │                   concurrent HPACK encoder modification 
│                        │     ├ Description     : HTTP/2 servers could end up crashing due to inadvertently
│                        │     │                   modifying its HPACK encoder concurrently. This happens
│                        │     │                   because the server modifies the HPACK encoder from two
│                        │     │                   goroutines without synchronization: one uses the encoder to
│                        │     │                   encode a HEADERS frame as part of a response sent to a
│                        │     │                   client and the other modifies the encoder's table size when
│                        │     │                   handling a SETTINGS frame containing
│                        │     │                   SETTINGS_HEADER_TABLE_SIZE that a client sends. A malicious
│                        │     │                   client can repeatedly send a request while changing the
│                        │     │                   header table size to crash the server. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-362
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ alma   : 3 
│                        │     │                  ├ amazon : 3 
│                        │     │                  ├ azure  : 3 
│                        │     │                  ├ bitnami: 3 
│                        │     │                  ├ redhat : 2 
│                        │     │                  ├ rocky  : 3 
│                        │     │                  ╰ ubuntu : 2 
│                        │     ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │     │                  │         │           N/A:H 
│                        │     │                  │         ╰ V3Score : 7.5 
│                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                        │     │                            │           N/A:H 
│                        │     │                            ╰ V3Score : 5.9 
│                        │     ├ References                                                                     
│                        │     │                  ──────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-97032         
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-97032                
│                        │     │                  https://bugzilla.redhat.com/2548334                           
│                        │     │                  https://bugzilla.redhat.com/2548336                           
│                        │     │                  https://bugzilla.redhat.com/2548344                           
│                        │     │                  https://bugzilla.redhat.com/2556068                           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │     │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │     │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │     │                  https://github.com/golang/go/issues/81867                     
│                        │     │                  https://go.dev/cl/847188                                      
│                        │     │                  https://go.dev/cl/847313                                      
│                        │     │                  https://go.dev/issue/81867                                    
│                        │     │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │     │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97032               
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6617                          
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-97032               
│                        │     │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-08T23:17:06.213Z 
│                        │     ╰ LastModifiedDate: 2026-10-15T16:18:24.967Z 
│                        ├ [7] ╭ VulnerabilityID : CVE-2026-97045 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6866
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.57.0 
│                        │     │                  ╰ UID : a1ff89bcf13d7003 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.62.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97045 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:4f2a6c6187c46610a6427c43e1308fc11ffbaf3c538b7a7b684d0
│                        │     │                   b5c7398545c 
│                        │     ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Cross-Site
│                        │     │                   Scripting via improper namespace handling during HTML
│                        │     │                   rendering 
│                        │     ├ Description     : In childTextNodesAreLiteral, walking up the tree previously
│                        │     │                   stopped at the nearest foreign ancestor once an HTML
│                        │     │                   integration point was found. However, that integration point
│                        │     │                    may itself be a descendant of an element that was
│                        │     │                   foster-parented into a foreign namespace (such as <mglyph>
│                        │     │                   or <malignmark> fostered under <mtext>), causing a parser to
│                        │     │                    resolve the subtree in a different foreign namespace upon
│                        │     │                   re-parsing the rendered output. Continue walking the full
│                        │     │                   ancestor chain and verify that every transition from a
│                        │     │                   non-empty namespace occurs at an HTML integration point
│                        │     │                   before emitting literal text. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                 
│                        │     │                  ──────
│                        │     │                  CWE-79
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 3 
│                        │     │                  ├ azure : 2 
│                        │     │                  ╰ redhat: 2 
│                        │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L
│                        │     │                           │           /A:N 
│                        │     │                           ╰ V3Score : 6.1 
│                        │     ├ References                                                                
│                        │     │                  ─────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-97045    
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-97045           
│                        │     │                  https://go.dev/cl/855121                                 
│                        │     │                  https://go.dev/issue/82622                               
│                        │     │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97045          
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6866                     
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-97045          
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-27T22:19:22.613Z 
│                        │     ╰ LastModifiedDate: 2026-11-04T17:17:38.33Z 
│                        ╰ [8] ╭ VulnerabilityID : CVE-2026-56851 
│                              ├ VendorIDs                    
│                              │                  ────────────
│                              │                  GO-2026-6629
│                              │                  
│                              ├ PkgID           : golang.org/x/text@v0.40.0 
│                              ├ PkgName         : golang.org/x/text 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/text@v0.40.0 
│                              │                  ╰ UID : 966c369de131ff49 
│                              ├ InstalledVersion: v0.40.0 
│                              ├ FixedVersion    : 0.41.0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56851 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:cc540c2d3c8afd731f01ec65197b32767fb01b5e9e84b5131d470
│                              │                   d83cdb74688 
│                              ├ Title           : golang.org/x/text: golang.org/x/text: Denial of Service via
│                              │                   out-of-bounds slice error in Nickname profile 
│                              ├ Description     : The Nickname profile can panic with an out-of-bounds slice
│                              │                   error when transforming crafted input into a short
│                              │                   destination buffer. 
│                              ├ Severity        : HIGH 
│                              ├ CweIDs                  
│                              │                  ───────
│                              │                  CWE-787
│                              │                  
│                              ├ VendorSeverity   ╭ azure : 3 
│                              │                  ├ redhat: 3 
│                              │                  ╰ ubuntu: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                              │                           │           /A:H 
│                              │                           ╰ V3Score : 7.5 
│                              ├ References                                                            
│                              │                  ─────────────────────────────────────────────────────
│                              │                  https://access.redhat.com/security/cve/CVE-2026-56851
│                              │                  https://advisory.echohq.com/cve/CVE-2026-56851       
│                              │                  https://github.com/golang/go/issues/80112            
│                              │                  https://go.dev/cl/793360                             
│                              │                  https://go.dev/issue/80112                           
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56851      
│                              │                  https://pkg.go.dev/vuln/GO-2026-6629                 
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-56851      
│                              │                  
│                              ├ PublishedDate   : 2026-10-07T18:17:20.903Z 
│                              ╰ LastModifiedDate: 2026-10-08T21:35:53.89Z 
├ [10] ╭ Target         : usr/bin/pebble 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : CVE-2026-97054 
│                              ├ VendorIDs                    
│                              │                  ────────────
│                              │                  GO-2026-6859
│                              │                  
│                              ├ PkgID           : stdlib@v1.27.3 
│                              ├ PkgName         : stdlib 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.27.3 
│                              │                  ╰ UID : e374b4c8f0056732 
│                              ├ InstalledVersion: v1.27.3 
│                              ├ FixedVersion    : 1.26.11, 1.27.4 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97054 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:a3fd651482fc0e37ded276a28c24a209a2a2f616aed28f2e090ee
│                              │                   608e2a9e65e 
│                              ├ Title           : net/http: golang: net/http: Denial of Service via race
│                              │                   condition when handling oversized HTTP/1 requests 
│                              ├ Description     : For HTTP/1 servers, when MaxBytesReader's limit is exceeded,
│                              │                    "Connection: close" header is automatically set without
│                              │                   synchronization, which might race with another header being
│                              │                   set explicitly in the server handler. As a result, an HTTP/1
│                              │                    server that utilizes MaxBytesReader or MaxBytesHandler can
│                              │                   crash due to runtime panic if its handler reads the request
│                              │                   body concurrently with writing the response header. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                  
│                              │                  ───────
│                              │                  CWE-362
│                              │                  CWE-820
│                              │                  
│                              ├ VendorSeverity   ╭ alma       : 2 
│                              │                  ├ amazon     : 2 
│                              │                  ├ bitnami    : 2 
│                              │                  ├ oracle-oval: 2 
│                              │                  ├ photon     : 2 
│                              │                  ├ redhat     : 2 
│                              │                  ╰ rocky      : 2 
│                              ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                              │                  │         │           N/A:H 
│                              │                  │         ╰ V3Score : 5.9 
│                              │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:
│                              │                            │           N/A:H 
│                              │                            ╰ V3Score : 5.9 
│                              ├ References                                                                    
│                              │                  ─────────────────────────────────────────────────────────────
│                              │                  https://access.redhat.com/errata/RHSA-2026:102586            
│                              │                  https://access.redhat.com/errata/RHSA-2026:102592            
│                              │                  https://access.redhat.com/security/cve/CVE-2026-97054        
│                              │                  https://bugzilla.redhat.com/2571442                          
│                              │                  https://bugzilla.redhat.com/2571443                          
│                              │                  https://bugzilla.redhat.com/2571444                          
│                              │                  https://bugzilla.redhat.com/2571445                          
│                              │                  https://bugzilla.redhat.com/2571446                          
│                              │                  https://bugzilla.redhat.com/2571447                          
│                              │                  https://bugzilla.redhat.com/2571448                          
│                              │                  https://bugzilla.redhat.com/2571449                          
│                              │                  https://bugzilla.redhat.com/2571450                          
│                              │                  https://bugzilla.redhat.com/2571451                          
│                              │                  https://bugzilla.redhat.com/2571452                          
│                              │                  https://bugzilla.redhat.com/2571453                          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571442          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571443          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571444          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571445          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571446          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571447          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571448          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571449          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571450          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571451          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571452          
│                              │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571453          
│                              │                  https://creativecommons.org/licenses/by/4.0/                 
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97033
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97034
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97035
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97036
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97037
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97038
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97039
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97040
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97041
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97042
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97043
│                              │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97054
│                              │                  https://errata.almalinux.org/8/ALSA-2026-102592.html         
│                              │                  https://errata.rockylinux.org/RLSA-2026:102586               
│                              │                  https://go.dev/cl/862185                                     
│                              │                  https://go.dev/issue/82563                                   
│                              │                  https://groups.google.com/g/golang-announce/c/iY8TY0wWgbM    
│                              │                  https://linux.oracle.com/cve/CVE-2026-97054.html             
│                              │                  https://linux.oracle.com/errata/ELSA-2026-102592.html        
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97054              
│                              │                  https://pkg.go.dev/vuln/GO-2026-6859                         
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-97054              
│                              │                  
│                              ├ PublishedDate   : 2026-11-11T05:19:58.943Z 
│                              ╰ LastModifiedDate: 2026-11-16T16:17:56.29Z 
├ [11] ╭ Target         : usr/bin/rootlesskit 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : GO-2026-5932 
│                        │     ├ PkgID           : golang.org/x/crypto@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/crypto 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.57.0 
│                        │     │                  ╰ UID : 70a06f84e00da99c 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.58.1-0.20261009181718-2f1f834330b2 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:07aa9d0f4e569145c823a9e2647341f9ff037948414d09160afc1
│                        │     │                   54372d1251a 
│                        │     ├ Title           : The golang.org/x/crypto/openpgp package is unmaintained,
│                        │     │                   unsafe by design, and has known security issues 
│                        │     ├ Description     : The golang.org/x/crypto/openpgp package is unsafe by design,
│                        │     │                    has numerous known security issues, is not maintained, and
│                        │     │                   should not be used.
│                        │     │                   
│                        │     │                   If you are required to interoperate with OpenPGP systems and
│                        │     │                    need a maintained package, consider
│                        │     │                   github.com/ProtonMail/go-crypto/openpgp which is a
│                        │     │                   maintained fork that aims to be a drop-in replacement for
│                        │     │                   this package. 
│                        │     ├ Severity        : UNKNOWN 
│                        │     ╰ References                                           
│                        │                        ────────────────────────────────────
│                        │                        https://go.dev/issue/44226          
│                        │                        https://go.dev/issue/81227          
│                        │                        https://pkg.go.dev/vuln/GO-2026-5932
│                        │                        
│                        ├ [1] ╭ VulnerabilityID : CVE-2026-78661 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6860
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.60.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.60.0 
│                        │     │                  ╰ UID : 2a1c990721e0b019 
│                        │     ├ InstalledVersion: v0.60.0 
│                        │     ├ FixedVersion    : 0.62.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78661 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:1d002a3ff31d770bca1256539dc0e95fb29222c9ff481558050d6
│                        │     │                   f2683470eb6 
│                        │     ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Denial of
│                        │     │                   Service via crafted HTML input 
│                        │     ├ Description     : When coalescing adjacent text nodes in addText and
│                        │     │                   fosterParent, appending to an existing TextNode's Data via
│                        │     │                   string concatenation (n.Data += text) reallocated and copied
│                        │     │                    the accumulated string on every token. Inputs containing
│                        │     │                   many short text runs separated by ignored end tags (such as
│                        │     │                   "a</x>") caused O(n^2) allocations and byte copies.
│                        │     │                   Accumulate coalesced text in per-node byte slices during
│                        │     │                   parsing and materialize Data strings once at the end of
│                        │     │                   parse. 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-407
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 3 
│                        │     │                  ├ azure : 2 
│                        │     │                  ╰ redhat: 3 
│                        │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 7.5 
│                        │     ├ References                                                                
│                        │     │                  ─────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78661    
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78661           
│                        │     │                  https://go.dev/cl/849365                                 
│                        │     │                  https://go.dev/issue/82224                               
│                        │     │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78661          
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6860                     
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78661          
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-27T22:18:05.93Z 
│                        │     ╰ LastModifiedDate: 2026-11-04T17:17:37.673Z 
│                        ╰ [2] ╭ VulnerabilityID : CVE-2026-97045 
│                              ├ VendorIDs                    
│                              │                  ────────────
│                              │                  GO-2026-6866
│                              │                  
│                              ├ PkgID           : golang.org/x/net@v0.60.0 
│                              ├ PkgName         : golang.org/x/net 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.60.0 
│                              │                  ╰ UID : 2a1c990721e0b019 
│                              ├ InstalledVersion: v0.60.0 
│                              ├ FixedVersion    : 0.62.0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97045 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:5334277e42f9cfa42ebaf389d6f536fab0da84e26cb3b35ac7838
│                              │                   949e8d84a2c 
│                              ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Cross-Site
│                              │                   Scripting via improper namespace handling during HTML
│                              │                   rendering 
│                              ├ Description     : In childTextNodesAreLiteral, walking up the tree previously
│                              │                   stopped at the nearest foreign ancestor once an HTML
│                              │                   integration point was found. However, that integration point
│                              │                    may itself be a descendant of an element that was
│                              │                   foster-parented into a foreign namespace (such as <mglyph>
│                              │                   or <malignmark> fostered under <mtext>), causing a parser to
│                              │                    resolve the subtree in a different foreign namespace upon
│                              │                   re-parsing the rendered output. Continue walking the full
│                              │                   ancestor chain and verify that every transition from a
│                              │                   non-empty namespace occurs at an HTML integration point
│                              │                   before emitting literal text. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                 
│                              │                  ──────
│                              │                  CWE-79
│                              │                  
│                              ├ VendorSeverity   ╭ amazon: 3 
│                              │                  ├ azure : 2 
│                              │                  ╰ redhat: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 6.1 
│                              ├ References                                                                
│                              │                  ─────────────────────────────────────────────────────────
│                              │                  https://access.redhat.com/security/cve/CVE-2026-97045    
│                              │                  https://advisory.echohq.com/cve/CVE-2026-97045           
│                              │                  https://go.dev/cl/855121                                 
│                              │                  https://go.dev/issue/82622                               
│                              │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97045          
│                              │                  https://pkg.go.dev/vuln/GO-2026-6866                     
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-97045          
│                              │                  
│                              ├ PublishedDate   : 2026-10-27T22:19:22.613Z 
│                              ╰ LastModifiedDate: 2026-11-04T17:17:38.33Z 
├ [12] ╭ Target         : usr/libexec/docker/cli-plugins/docker-buildx 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-41567 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-x86f-5xw2-fm2r
│                        │     │                  
│                        │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │     ├ PkgName         : github.com/docker/docker 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompa
│                        │     │                  │       tible 
│                        │     │                  ╰ UID : ff7f1d4ae645a198 
│                        │     ├ InstalledVersion: v28.5.2+incompatible 
│                        │     ├ Status          : affected 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-41567 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:f069d955e560a0393cd08d91f066dc0055003918e53c45c2d77e9
│                        │     │                   384054a1a99 
│                        │     ├ Title           : docker: Moby/Docker Engine: Arbitrary Code Execution via
│                        │     │                   malicious container image and compressed archive upload 
│                        │     ├ Description     : Moby is an open source container framework. In versions
│                        │     │                   prior to 29.5.1 and in moby/moby v2 prior to v2.0.0-beta.14,
│                        │     │                    when a compressed archive is uploaded to a container via
│                        │     │                   `PUT /containers/{id}/archive` or piped through `docker cp
│                        │     │                   -`, the daemon resolves decompression binaries (such as `xz`
│                        │     │                    or `unpigz`) from the container's filesystem rather than
│                        │     │                   the host's due to incorrect ordering of operations. A
│                        │     │                   malicious container image containing a trojanized
│                        │     │                   decompression binary can achieve arbitrary code execution
│                        │     │                   with full daemon privileges, including host root UID and
│                        │     │                   unrestricted capabilities, when a user uploads a compressed
│                        │     │                   (xz or gzip) archive into that container. This issue is
│                        │     │                   fixed in Docker Engine 29.5.1 and moby/moby v2.0.0-beta.14.
│                        │     │                   Workarounds include only running containers from trusted
│                        │     │                   images, using authorization plugins to restrict access to
│                        │     │                   the `PUT /containers/{id}/archive` endpoint, and avoiding
│                        │     │                   piping compressed archives into containers created from
│                        │     │                   untrusted images 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-427
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ alma       : 3 
│                        │     │                  ├ amazon     : 3 
│                        │     │                  ├ ghsa       : 3 
│                        │     │                  ├ oracle-oval: 3 
│                        │     │                  ├ photon     : 3 
│                        │     │                  ├ redhat     : 3 
│                        │     │                  ╰ rocky      : 3 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:H
│                        │     │                  │        │           /A:N 
│                        │     │                  │        ╰ V3Score : 7.2 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:H
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 7.5 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:37387             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:41030             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:42852             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:44622             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:51057             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:97229             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:97562             
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-41567        
│                        │     │                  https://bugzilla.redhat.com/2485356                          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467822          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2485356          
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33811
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-41567
│                        │     │                  https://errata.almalinux.org/10/ALSA-2026-97229.html         
│                        │     │                  https://errata.rockylinux.org/RLSA-2026:97562                
│                        │     │                  https://github.com/moby/moby                                 
│                        │     │                  https://github.com/moby/moby/security/advisories/GHSA-x86f-5x
│                        │     │                  w2-fm2r                                                      
│                        │     │                  https://linux.oracle.com/cve/CVE-2026-41567.html             
│                        │     │                                                                               
│                        │     │                  https://linux.oracle.com/errata/ELSA-2026-97562.html         
│                        │     │                                                                               
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-41567              
│                        │     │                                                                               
│                        │     │                  https://security.access.redhat.com/data/csaf/v2/vex/2026/cve-
│                        │     │                  2026-41567.json                                              
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-41567              
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-06-05T02:17:13.817Z 
│                        │     ╰ LastModifiedDate: 2026-09-09T13:19:53.313Z 
│                        ├ [1] ╭ VulnerabilityID : CVE-2026-42306 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-rg2x-37c3-w2rh
│                        │     │                  
│                        │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │     ├ PkgName         : github.com/docker/docker 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompa
│                        │     │                  │       tible 
│                        │     │                  ╰ UID : ff7f1d4ae645a198 
│                        │     ├ InstalledVersion: v28.5.2+incompatible 
│                        │     ├ Status          : affected 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-42306 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:07badfe5c860cf45ca3e101368f6d03af44087ad222d2310473b0
│                        │     │                   8b5a015256d 
│                        │     ├ Title           : github.com/docker/docker: github.com/moby/moby: Moby
│                        │     │                   container framework: Host file overwrite via race condition
│                        │     │                   in docker cp mount setup 
│                        │     ├ Description     : Moby is an open source container framework. In Docker Engine
│                        │     │                    prior to version 29.5.1, Docker Daemon versions 28.5.2 and
│                        │     │                   prior, and Moby Daemon prior to version 2.0.0-beta.14, a
│                        │     │                   race condition during docker cp mount setup allows a
│                        │     │                   malicious container to redirect a bind mount target to an
│                        │     │                   arbitrary host path, potentially overwriting host files or
│                        │     │                   causing denial of service. This issue has been patched in
│                        │     │                   Docker Engine version 29.5.1 and Moby Daemon version
│                        │     │                   2.0.0-beta.14. 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-61 
│                        │     │                  CWE-367
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 3 
│                        │     │                  ├ ghsa  : 3 
│                        │     │                  ├ nvd   : 3 
│                        │     │                  ├ photon: 3 
│                        │     │                  ╰ redhat: 3 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:H
│                        │     │                  │        │           /A:H 
│                        │     │                  │        ╰ V3Score : 7.2 
│                        │     │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:H
│                        │     │                  │        │           /A:H 
│                        │     │                  │        ╰ V3Score : 7.2 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:H
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 7.2 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-42306        
│                        │     │                  https://github.com/moby/moby                                 
│                        │     │                  https://github.com/moby/moby/security/advisories/GHSA-rg2x-37
│                        │     │                  c3-w2rh                                                      
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-42306              
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-42306              
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-06-12T19:16:27.49Z 
│                        │     ╰ LastModifiedDate: 2026-06-17T10:47:39.96Z 
│                        ├ [2] ╭ VulnerabilityID : CVE-2026-33997 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-pxq6-2prw-chj9
│                        │     │                  
│                        │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │     ├ PkgName         : github.com/docker/docker 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompa
│                        │     │                  │       tible 
│                        │     │                  ╰ UID : ff7f1d4ae645a198 
│                        │     ├ InstalledVersion: v28.5.2+incompatible 
│                        │     ├ FixedVersion    : 29.3.1 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-33997 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:ab76134be9d022a9354af97d9aedebb63cfa02b4f9dce0920a87b
│                        │     │                   0d51d56328c 
│                        │     ├ Title           : moby: docker: github.com/moby/moby: Moby: Privilege
│                        │     │                   validation bypass during plugin installation 
│                        │     ├ Description     : Moby is an open source container framework. Prior to version
│                        │     │                    29.3.1, a security vulnerability has been detected that
│                        │     │                   allows plugins privilege validation to be bypassed during
│                        │     │                   docker plugin install. Due to an error in the daemon's
│                        │     │                   privilege comparison logic, the daemon may incorrectly
│                        │     │                   accept a privilege set that differs from the one approved by
│                        │     │                    the user. Plugins that request exactly one privilege are
│                        │     │                   also affected, because no comparison is performed at all.
│                        │     │                   This issue has been patched in version 29.3.1. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-193
│                        │     │                  CWE-266
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 2 
│                        │     │                  ├ ghsa  : 2 
│                        │     │                  ├ nvd   : 3 
│                        │     │                  ├ photon: 3 
│                        │     │                  ╰ redhat: 3 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                        │     │                  │        │           /A:N 
│                        │     │                  │        ╰ V3Score : 6.8 
│                        │     │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H
│                        │     │                  │        │           /A:N 
│                        │     │                  │        ╰ V3Score : 8.1 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:R/S:C/C:H/I:H
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 8.4 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:21769             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:22347             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:23345             
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-33997        
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2453277          
│                        │     │                  https://docs.docker.com/engine/extend/legacy_plugins         
│                        │     │                  https://github.com/moby/moby                                 
│                        │     │                  https://github.com/moby/moby/commit/f4d6f25bf0c3fa12d4968320a
│                        │     │                  45685947756a22a                                              
│                        │     │                  https://github.com/moby/moby/releases/tag/docker-v29.3.1     
│                        │     │                                                                               
│                        │     │                  https://github.com/moby/moby/security/advisories/GHSA-pxq6-2p
│                        │     │                  rw-chj9                                                      
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-33997              
│                        │     │                                                                               
│                        │     │                  https://security.access.redhat.com/data/csaf/v2/vex/2026/cve-
│                        │     │                  2026-33997.json                                              
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-33997              
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-03-31T03:15:57.523Z 
│                        │     ╰ LastModifiedDate: 2026-09-09T13:19:32.963Z 
│                        ├ [3] ╭ VulnerabilityID : CVE-2026-41568 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-vp62-88p7-qqf5
│                        │     │                  
│                        │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │     ├ PkgName         : github.com/docker/docker 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompa
│                        │     │                  │       tible 
│                        │     │                  ╰ UID : ff7f1d4ae645a198 
│                        │     ├ InstalledVersion: v28.5.2+incompatible 
│                        │     ├ Status          : affected 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-41568 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:d858d4ca49d26c2e2570e35b030be2b400c567730b8534487e448
│                        │     │                   70011741769 
│                        │     ├ Title           : github.com/docker/docker: github.com/moby/moby: Moby: Denial
│                        │     │                    of Service via race condition in docker cp mount setup 
│                        │     ├ Description     : Moby is an open source container framework. In Docker Engine
│                        │     │                    prior to version 29.5.1, Docker Daemon versions 28.5.2 and
│                        │     │                   prior, and Moby Daemon prior to version 2.0.0-beta.14, a
│                        │     │                   race condition during docker cp mount setup allows a
│                        │     │                   malicious container to create empty files or directories at
│                        │     │                   arbitrary absolute paths on the host filesystem. This issue
│                        │     │                   has been patched in Docker Engine version 29.5.1 and Moby
│                        │     │                   Daemon version 2.0.0-beta.14. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-81 
│                        │     │                  CWE-367
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ ghsa  : 2 
│                        │     │                  ╰ redhat: 1 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:L
│                        │     │                  │        │           /A:H 
│                        │     │                  │        ╰ V3Score : 6 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:L
│                        │     │                           │           /A:L 
│                        │     │                           ╰ V3Score : 3.9 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-41568        
│                        │     │                  https://github.com/moby/moby                                 
│                        │     │                  https://github.com/moby/moby/security/advisories/GHSA-vp62-88
│                        │     │                  p7-qqf5                                                      
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-41568              
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-41568              
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-06-12T19:16:26.907Z 
│                        │     ╰ LastModifiedDate: 2026-06-17T10:46:51.787Z 
│                        ├ [4] ╭ VulnerabilityID : CVE-2026-92542 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-6m9p-4h64-m6vh
│                        │     │                  
│                        │     ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │     ├ PkgName         : github.com/docker/docker 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincompa
│                        │     │                  │       tible 
│                        │     │                  ╰ UID : ff7f1d4ae645a198 
│                        │     ├ InstalledVersion: v28.5.2+incompatible 
│                        │     ├ FixedVersion    : 25.0.19-0.20260930191804-250d0dd1b699 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-92542 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:64b954772231d77d8a2ef966fc8c13d8e925584a5fc6e1a5ae3bb
│                        │     │                   5a57f8f70d7 
│                        │     ├ Title           : github.com/moby/moby: Moby: Unauthorized traffic injection
│                        │     │                   via forged VXLAN datagrams 
│                        │     ├ Description     : The firewall rules which mark VXLAN datagrams for encryption
│                        │     │                    indiscriminately match both authentic VXLAN datagrams sent
│                        │     │                   from the kernel and forged datagrams sent by user processes.
│                        │     │                    Any packet sent from the host network namespace of a Linux
│                        │     │                   Swarm node is encrypted with the overlay-network IPsec
│                        │     │                   parameters which meets the following criteria:
│                        │     │                   
│                        │     │                   - UDP datagram
│                        │     │                   - Destination port is the Swarm data-path port
│                        │     │                   - Datagram starts with a VXLAN header for the VNI of an
│                        │     │                   encrypted overlay network which any running container on the
│                        │     │                    node is connected to 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-290
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 3 
│                        │     │                  ├ azure : 2 
│                        │     │                  ├ ghsa  : 2 
│                        │     │                  ╰ redhat: 3 
│                        │     ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:N/
│                        │     │                  │        │            VI:H/VA:H/SC:N/SI:N/SA:N 
│                        │     │                  │        ╰ V40Score : 6.9 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:H
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 7.1 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-92542        
│                        │     │                  https://github.com/moby/moby                                 
│                        │     │                  https://github.com/moby/moby/commit/1150173bb7e8c76866125aafe
│                        │     │                  107eb3135e8e6eb                                              
│                        │     │                  https://github.com/moby/moby/commit/250d0dd1b69942c9aa05fddd8
│                        │     │                  51414d1824c0534                                              
│                        │     │                  https://github.com/moby/moby/commit/7661845b294b7dc0dcfda5b75
│                        │     │                  5cd99a65ef511b8                                              
│                        │     │                  https://github.com/moby/moby/releases/tag/docker-v29.8.2     
│                        │     │                                                                               
│                        │     │                  https://github.com/moby/moby/security/advisories/GHSA-6m9p-4h
│                        │     │                  64-m6vh                                                      
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-92542              
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-92542              
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-07T17:17:02.58Z 
│                        │     ╰ LastModifiedDate: 2026-10-08T20:46:35.26Z 
│                        ├ [5] ╭ VulnerabilityID : CVE-2026-17106 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-hfg8-hc9c-6c3h
│                        │     │                  
│                        │     ├ PkgID           : github.com/moby/go-archive@v0.2.0 
│                        │     ├ PkgName         : github.com/moby/go-archive 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/moby/go-archive@v0.2.0 
│                        │     │                  ╰ UID : 8806660e6ada6dff 
│                        │     ├ InstalledVersion: v0.2.0 
│                        │     ├ FixedVersion    : 0.3.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-17106 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:0b7c0555a838fdf479c4a878c2e210d2ba99914837967d2b08148
│                        │     │                   671eaf81894 
│                        │     ├ Title           : github.com/moby/go-archive: moby/go-archive: Arbitrary file
│                        │     │                   write via link following in tar extraction 
│                        │     ├ Description     : The tar extraction routines in moby/go-archive (Unpack,
│                        │     │                   UnpackLayer, Untar/UntarUncompressed, and the ApplyLayer
│                        │     │                   helpers) do not confine filesystem operations to the
│                        │     │                   destination directory. The extractor decides where each
│                        │     │                   archive entry lands using lexical string checks and then
│                        │     │                   performs the filesystem operation on a path that is resolved
│                        │     │                    by the OS, so links introduced by the archive can be
│                        │     │                   followed out of the destination directory. An attacker who
│                        │     │                   controls the contents of an archive can create or overwrite
│                        │     │                   files at arbitrary paths writable by the extracting
│                        │     │                   process. 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                 
│                        │     │                  ──────
│                        │     │                  CWE-59
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ alma       : 3 
│                        │     │                  ├ amazon     : 3 
│                        │     │                  ├ azure      : 3 
│                        │     │                  ├ bitnami    : 3 
│                        │     │                  ├ ghsa       : 3 
│                        │     │                  ├ oracle-oval: 3 
│                        │     │                  ├ redhat     : 3 
│                        │     │                  ╰ rocky      : 3 
│                        │     ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:H
│                        │     │                  │         │            /VI:H/VA:H/SC:N/SI:N/SA:N 
│                        │     │                  │         ╰ V40Score : 7.1 
│                        │     │                  ├ ghsa    ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:H
│                        │     │                  │         │            /VI:H/VA:H/SC:N/SI:N/SA:N 
│                        │     │                  │         ╰ V40Score : 7.1 
│                        │     │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:
│                        │     │                            │           H/A:H 
│                        │     │                            ╰ V3Score : 7.8 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:69961             
│                        │     │                  https://access.redhat.com/errata/RHSA-2026:98554             
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-17106        
│                        │     │                  https://bugzilla.redhat.com/2515815                          
│                        │     │                  https://bugzilla.redhat.com/2515820                          
│                        │     │                  https://bugzilla.redhat.com/2515827                          
│                        │     │                  https://bugzilla.redhat.com/2515838                          
│                        │     │                  https://bugzilla.redhat.com/2515839                          
│                        │     │                  https://bugzilla.redhat.com/2515840                          
│                        │     │                  https://bugzilla.redhat.com/2518147                          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2480684          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2508234          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515840          
│                        │     │                  https://bugzilla.redhat.com/show_bug.cgi?id=2518147          
│                        │     │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-17106
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-19730
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-39830
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56859
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860
│                        │     │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862
│                        │     │                  https://docs.docker.com/desktop/release-notes/#4860          
│                        │     │                  https://docs.docker.com/engine/release-notes/29/#2970        
│                        │     │                  https://errata.almalinux.org/10/ALSA-2026-98554.html         
│                        │     │                  https://errata.rockylinux.org/RLSA-2026:69961                
│                        │     │                  https://github.com/bikini/exploitarium/tree/main/docker-cp-co
│                        │     │                  pyout-destination-escape                                     
│                        │     │                  https://github.com/docker/cli/releases/tag/v29.7.0           
│                        │     │                                                                               
│                        │     │                  https://github.com/docker/compose/releases/tag/v5.4.0        
│                        │     │                                                                               
│                        │     │                  https://github.com/docker/sbx-releases/releases/tag/v0.38.0  
│                        │     │                                                                               
│                        │     │                  https://github.com/masasron/CopyEscape-CVE-2026-17106        
│                        │     │                                                                               
│                        │     │                  https://github.com/moby/go-archive                           
│                        │     │                                                                               
│                        │     │                  https://github.com/moby/go-archive/releases/tag/v0.3.0       
│                        │     │                                                                               
│                        │     │                  https://github.com/moby/go-archive/security/advisories/GHSA-h
│                        │     │                  fg8-hc9c-6c3h                                                
│                        │     │                  https://github.com/moby/moby/issues/52948                    
│                        │     │                                                                               
│                        │     │                  https://github.com/moby/moby/releases/tag/docker-v29.7.0     
│                        │     │                                                                               
│                        │     │                  https://linux.oracle.com/cve/CVE-2026-17106.html             
│                        │     │                                                                               
│                        │     │                  https://linux.oracle.com/errata/ELSA-2026-98554.html         
│                        │     │                                                                               
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-17106              
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-17106              
│                        │     │                                                                               
│                        │     │                  https://www.imperva.com/blog/copyescape-taking-over-docker-ho
│                        │     │                  sts-with-docker-cp                                           
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-08-18T19:16:45.03Z 
│                        │     ╰ LastModifiedDate: 2026-08-28T15:29:44.967Z 
│                        ╰ [6] ╭ VulnerabilityID : GO-2026-5932 
│                              ├ PkgID           : golang.org/x/crypto@v0.58.0 
│                              ├ PkgName         : golang.org/x/crypto 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.58.0 
│                              │                  ╰ UID : 47b0163366bd6405 
│                              ├ InstalledVersion: v0.58.0 
│                              ├ FixedVersion    : 0.58.1-0.20261009181718-2f1f834330b2 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:b1bbda0f3b31b3087defb36b003d3610f02b72016168543a94f70
│                              │                   f0112d192f6 
│                              ├ Title           : The golang.org/x/crypto/openpgp package is unmaintained,
│                              │                   unsafe by design, and has known security issues 
│                              ├ Description     : The golang.org/x/crypto/openpgp package is unsafe by design,
│                              │                    has numerous known security issues, is not maintained, and
│                              │                   should not be used.
│                              │                   
│                              │                   If you are required to interoperate with OpenPGP systems and
│                              │                    need a maintained package, consider
│                              │                   github.com/ProtonMail/go-crypto/openpgp which is a
│                              │                   maintained fork that aims to be a drop-in replacement for
│                              │                   this package. 
│                              ├ Severity        : UNKNOWN 
│                              ╰ References                                           
│                                                 ────────────────────────────────────
│                                                 https://go.dev/issue/44226          
│                                                 https://go.dev/issue/81227          
│                                                 https://pkg.go.dev/vuln/GO-2026-5932
│                                                 
├ [13] ╭ Target         : usr/libexec/docker/cli-plugins/docker-compose 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-128085 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-q7gw-24fr-5p69
│                        │     │                  
│                        │     ├ PkgID           : go.opentelemetry.io/otel/sdk@v1.46.0 
│                        │     ├ PkgName         : go.opentelemetry.io/otel/sdk 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/sdk@v1.46.0 
│                        │     │                  ╰ UID : 7ab8ca6c63762c26 
│                        │     ├ InstalledVersion: v1.46.0 
│                        │     ├ FixedVersion    : 1.47.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:3e86cff4cf65f259c16648aa889c268e9a7b605d0abcbf0b7ec46
│                        │     │                   826521aaeee 
│                        │     ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │     │                   go.opentelemetry.io/otel/sdk/log:
│                        │     │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │     │                   Service via attribute truncation bypass using Unicode
│                        │     │                   replacement characters 
│                        │     ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │     │                   From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │     │                   version 1.35.0 until version 1.47.0, the
│                        │     │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │     │                   truncation paths in sdk/internal/attrnorm,
│                        │     │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │     │                   valid U+FFFD replacement characters. This is a distinct
│                        │     │                   incomplete-fix defect in the replacement truncation code
│                        │     │                   introduced by the remediation for CVE-2026-81869. Values
│                        │     │                   composed of or dominated by those characters can therefore
│                        │     │                   exceed the configured character and memory bound in span,
│                        │     │                   log-record, and auto-instrumentation trace attributes.
│                        │     │                   Attacker-controlled telemetry attributes can increase
│                        │     │                   retained memory and pipeline pressure, while confidentiality
│                        │     │                    and integrity are not affected. This issue is fixed in
│                        │     │                   version 1.47.0. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-135
│                        │     │                  CWE-770
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ ghsa  : 2 
│                        │     │                  ╰ redhat: 2 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                  │        │           /A:L 
│                        │     │                  │        ╰ V3Score : 5.3 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:L 
│                        │     │                           ╰ V3Score : 5.3 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-128085       
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-128085              
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/commit/017
│                        │     │                  b08c7f1018b619991aaf6b2299d4beb9da1d3                        
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/log/v1.47.0                                           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/v1.47.0                                               
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/trace/v1.47.0                                             
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/security/a
│                        │     │                  dvisories/GHSA-q7gw-24fr-5p69                                
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │     ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [1] ╭ VulnerabilityID : CVE-2026-128085 
│                        │     ├ VendorIDs                           
│                        │     │                  ───────────────────
│                        │     │                  GHSA-q7gw-24fr-5p69
│                        │     │                  
│                        │     ├ PkgID           : go.opentelemetry.io/otel/trace@v1.46.0 
│                        │     ├ PkgName         : go.opentelemetry.io/otel/trace 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/trace@v1.46.0 
│                        │     │                  ╰ UID : b7b0fae76e1239d5 
│                        │     ├ InstalledVersion: v1.46.0 
│                        │     ├ FixedVersion    : 1.47.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ SeveritySource  : ghsa 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │     ├ DataSource       ╭ ID  : ghsa 
│                        │     │                  ├ Name: GitHub Security Advisory Go 
│                        │     │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+e
│                        │     │                          cosystem%3Ago 
│                        │     ├ Fingerprint     : sha256:08e5cd5453051282489d0a73aa3ff715996f0e2118402fe543628
│                        │     │                   f2762ce4e7a 
│                        │     ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │     │                   go.opentelemetry.io/otel/sdk/log:
│                        │     │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │     │                   Service via attribute truncation bypass using Unicode
│                        │     │                   replacement characters 
│                        │     ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │     │                   From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │     │                   version 1.35.0 until version 1.47.0, the
│                        │     │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │     │                   truncation paths in sdk/internal/attrnorm,
│                        │     │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │     │                   valid U+FFFD replacement characters. This is a distinct
│                        │     │                   incomplete-fix defect in the replacement truncation code
│                        │     │                   introduced by the remediation for CVE-2026-81869. Values
│                        │     │                   composed of or dominated by those characters can therefore
│                        │     │                   exceed the configured character and memory bound in span,
│                        │     │                   log-record, and auto-instrumentation trace attributes.
│                        │     │                   Attacker-controlled telemetry attributes can increase
│                        │     │                   retained memory and pipeline pressure, while confidentiality
│                        │     │                    and integrity are not affected. This issue is fixed in
│                        │     │                   version 1.47.0. 
│                        │     ├ Severity        : MEDIUM 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-135
│                        │     │                  CWE-770
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ ghsa  : 2 
│                        │     │                  ╰ redhat: 2 
│                        │     ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                  │        │           /A:L 
│                        │     │                  │        ╰ V3Score : 5.3 
│                        │     │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:L 
│                        │     │                           ╰ V3Score : 5.3 
│                        │     ├ References                                                                    
│                        │     │                  ─────────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-128085       
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-128085              
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/commit/017
│                        │     │                  b08c7f1018b619991aaf6b2299d4beb9da1d3                        
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/log/v1.47.0                                           
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/sdk/v1.47.0                                               
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/releases/t
│                        │     │                  ag/trace/v1.47.0                                             
│                        │     │                  https://github.com/open-telemetry/opentelemetry-go/security/a
│                        │     │                  dvisories/GHSA-q7gw-24fr-5p69                                
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-128085             
│                        │     │                                                                               
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │     ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [2] ╭ VulnerabilityID : GO-2026-5932 
│                        │     ├ PkgID           : golang.org/x/crypto@v0.57.0 
│                        │     ├ PkgName         : golang.org/x/crypto 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.57.0 
│                        │     │                  ╰ UID : 9acc41ef6db1ae5d 
│                        │     ├ InstalledVersion: v0.57.0 
│                        │     ├ FixedVersion    : 0.58.1-0.20261009181718-2f1f834330b2 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:04a9f24af07024bf6f70cc4ddc45131514eb1c2a28227dc6db698
│                        │     │                   ff960d1d4a8 
│                        │     ├ Title           : The golang.org/x/crypto/openpgp package is unmaintained,
│                        │     │                   unsafe by design, and has known security issues 
│                        │     ├ Description     : The golang.org/x/crypto/openpgp package is unsafe by design,
│                        │     │                    has numerous known security issues, is not maintained, and
│                        │     │                   should not be used.
│                        │     │                   
│                        │     │                   If you are required to interoperate with OpenPGP systems and
│                        │     │                    need a maintained package, consider
│                        │     │                   github.com/ProtonMail/go-crypto/openpgp which is a
│                        │     │                   maintained fork that aims to be a drop-in replacement for
│                        │     │                   this package. 
│                        │     ├ Severity        : UNKNOWN 
│                        │     ╰ References                                           
│                        │                        ────────────────────────────────────
│                        │                        https://go.dev/issue/44226          
│                        │                        https://go.dev/issue/81227          
│                        │                        https://pkg.go.dev/vuln/GO-2026-5932
│                        │                        
│                        ├ [3] ╭ VulnerabilityID : CVE-2026-78661 
│                        │     ├ VendorIDs                    
│                        │     │                  ────────────
│                        │     │                  GO-2026-6860
│                        │     │                  
│                        │     ├ PkgID           : golang.org/x/net@v0.60.0 
│                        │     ├ PkgName         : golang.org/x/net 
│                        │     ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.60.0 
│                        │     │                  ╰ UID : cdbd835137a2ba9c 
│                        │     ├ InstalledVersion: v0.60.0 
│                        │     ├ FixedVersion    : 0.62.0 
│                        │     ├ Status          : fixed 
│                        │     ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                        │     │                  │         27d73cc39c94286680d5 
│                        │     │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                        │     │                            7cad21b7d6ead91759cb 
│                        │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78661 
│                        │     ├ DataSource       ╭ ID  : govulndb 
│                        │     │                  ├ Name: The Go Vulnerability Database 
│                        │     │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │     ├ Fingerprint     : sha256:b64c5b3876e6df34e7b3efdff910bf10aa761531412d117c31264
│                        │     │                   46d117bb022 
│                        │     ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Denial of
│                        │     │                   Service via crafted HTML input 
│                        │     ├ Description     : When coalescing adjacent text nodes in addText and
│                        │     │                   fosterParent, appending to an existing TextNode's Data via
│                        │     │                   string concatenation (n.Data += text) reallocated and copied
│                        │     │                    the accumulated string on every token. Inputs containing
│                        │     │                   many short text runs separated by ignored end tags (such as
│                        │     │                   "a</x>") caused O(n^2) allocations and byte copies.
│                        │     │                   Accumulate coalesced text in per-node byte slices during
│                        │     │                   parsing and materialize Data strings once at the end of
│                        │     │                   parse. 
│                        │     ├ Severity        : HIGH 
│                        │     ├ CweIDs                  
│                        │     │                  ───────
│                        │     │                  CWE-407
│                        │     │                  
│                        │     ├ VendorSeverity   ╭ amazon: 3 
│                        │     │                  ├ azure : 2 
│                        │     │                  ╰ redhat: 3 
│                        │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                        │     │                           │           /A:H 
│                        │     │                           ╰ V3Score : 7.5 
│                        │     ├ References                                                                
│                        │     │                  ─────────────────────────────────────────────────────────
│                        │     │                  https://access.redhat.com/security/cve/CVE-2026-78661    
│                        │     │                  https://advisory.echohq.com/cve/CVE-2026-78661           
│                        │     │                  https://go.dev/cl/849365                                 
│                        │     │                  https://go.dev/issue/82224                               
│                        │     │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │     │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78661          
│                        │     │                  https://pkg.go.dev/vuln/GO-2026-6860                     
│                        │     │                  https://www.cve.org/CVERecord?id=CVE-2026-78661          
│                        │     │                  
│                        │     ├ PublishedDate   : 2026-10-27T22:18:05.93Z 
│                        │     ╰ LastModifiedDate: 2026-11-04T17:17:37.673Z 
│                        ╰ [4] ╭ VulnerabilityID : CVE-2026-97045 
│                              ├ VendorIDs                    
│                              │                  ────────────
│                              │                  GO-2026-6866
│                              │                  
│                              ├ PkgID           : golang.org/x/net@v0.60.0 
│                              ├ PkgName         : golang.org/x/net 
│                              ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.60.0 
│                              │                  ╰ UID : cdbd835137a2ba9c 
│                              ├ InstalledVersion: v0.60.0 
│                              ├ FixedVersion    : 0.62.0 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f44
│                              │                  │         27d73cc39c94286680d5 
│                              │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd4434
│                              │                            7cad21b7d6ead91759cb 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97045 
│                              ├ DataSource       ╭ ID  : govulndb 
│                              │                  ├ Name: The Go Vulnerability Database 
│                              │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                              ├ Fingerprint     : sha256:1b8a24ba83c2b8d8bd6a9418fcc8c928e4d8c152690146a1a3b34
│                              │                   86e305dd07f 
│                              ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Cross-Site
│                              │                   Scripting via improper namespace handling during HTML
│                              │                   rendering 
│                              ├ Description     : In childTextNodesAreLiteral, walking up the tree previously
│                              │                   stopped at the nearest foreign ancestor once an HTML
│                              │                   integration point was found. However, that integration point
│                              │                    may itself be a descendant of an element that was
│                              │                   foster-parented into a foreign namespace (such as <mglyph>
│                              │                   or <malignmark> fostered under <mtext>), causing a parser to
│                              │                    resolve the subtree in a different foreign namespace upon
│                              │                   re-parsing the rendered output. Continue walking the full
│                              │                   ancestor chain and verify that every transition from a
│                              │                   non-empty namespace occurs at an HTML integration point
│                              │                   before emitting literal text. 
│                              ├ Severity        : MEDIUM 
│                              ├ CweIDs                 
│                              │                  ──────
│                              │                  CWE-79
│                              │                  
│                              ├ VendorSeverity   ╭ amazon: 3 
│                              │                  ├ azure : 2 
│                              │                  ╰ redhat: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 6.1 
│                              ├ References                                                                
│                              │                  ─────────────────────────────────────────────────────────
│                              │                  CWE-79                                                   
│                              │                  https://advisory.echohq.com/cve/CVE-2026-97045           
│                              │                  https://go.dev/cl/855121                                 
│                              │                  https://go.dev/issue/82622                               
│                              │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                              │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97045          
│                              │                  https://pkg.go.dev/vuln/GO-2026-6866                     
│                              │                  https://www.cve.org/CVERecord?id=CVE-2026-97045          
│                              │                  
│                              ├ PublishedDate   : 2026-10-27T22:19:22.613Z 
│                              ╰ LastModifiedDate: 2026-11-04T17:17:38.33Z 
├ [14] ╭ Target         : usr/libexec/docker/cli-plugins/docker-model 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-81870 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-8wmf-6v46-5gfg
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/exporters/otlp/otlptrace@v1.35.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/exporters/otlp/otlptrace 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/exporters/otlp/o
│                        │      │                  │       tlptrace@v1.35.0 
│                        │      │                  ╰ UID : d1cb1abc526fa67e 
│                        │      ├ InstalledVersion: v1.35.0 
│                        │      ├ FixedVersion    : 1.45.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-81870 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:a8d8bfd7f179510e8fe69565ba1b5f87f35c3a03c92d461d7b6f
│                        │      │                   a9bbf3517909 
│                        │      ├ Title           : github.com/open-telemetry/opentelemetry-go:
│                        │      │                   OpenTelemetry-Go: Information disclosure via exporter
│                        │      │                   configuration logging 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From version 1.5.0 to 1.44.0, sdk/trace.NewTracerProvider
│                        │      │                   emits a TracerProvider created internal Info-level
│                        │      │                   diagnostic event whose MarshalLog implementations
│                        │      │                   recursively include span processor, exporter, and client
│                        │      │                   configuration. Applications that call otel.SetLogger to
│                        │      │                   enable OpenTelemetry internal Info logging can therefore
│                        │      │                   record OTLP gRPC and HTTP collector endpoints, the OTLP
│                        │      │                   HTTP Insecure flag, and complete Zipkin collector URLs. A
│                        │      │                   person or system with access to those logs can learn
│                        │      │                   internal collector topology and can recover credentials or
│                        │      │                   tokens embedded in Zipkin URL user information or query
│                        │      │                   strings. The default OpenTelemetry logger does not emit the
│                        │      │                    event, and this path does not log OTLP authentication
│                        │      │                   headers, TLS key material, or span payloads. This issue is
│                        │      │                   fixed in version 1.45.0. 
│                        │      ├ Severity        : LOW 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-200
│                        │      │                  CWE-532
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 1 
│                        │      │                  ├ ghsa  : 1 
│                        │      │                  ╰ redhat: 1 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:L
│                        │      │                  │        │            /VI:N/VA:N/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:
│                        │      │                           │           N/A:N 
│                        │      │                           ╰ V3Score : 3.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-81870       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-81870              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/3a
│                        │      │                  1412d2b3bc4e4231fbeac2ed42117ae541bb38                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/pull/8438
│                        │      │                                                                              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/exporters/zipkin/v1.45.0                                
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.45.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-8wmf-6v46-5gfg                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-16T20:17:32.733Z 
│                        │      ╰ LastModifiedDate: 2026-09-30T17:51:56.193Z 
│                        ├ [1]  ╭ VulnerabilityID : CVE-2026-81870 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-8wmf-6v46-5gfg
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptrace
│                        │      │                   grpc@v1.35.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptrace
│                        │      │                   grpc 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/exporters/otlp/o
│                        │      │                  │       tlptrace/otlptracegrpc@v1.35.0 
│                        │      │                  ╰ UID : c16def7d6fbd57d2 
│                        │      ├ InstalledVersion: v1.35.0 
│                        │      ├ FixedVersion    : 1.45.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-81870 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:1eb794570f0e06e81eaadccf69f0bd6dd4ba40f9f0e659bbf867
│                        │      │                   4bdd2e709575 
│                        │      ├ Title           : github.com/open-telemetry/opentelemetry-go:
│                        │      │                   OpenTelemetry-Go: Information disclosure via exporter
│                        │      │                   configuration logging 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From version 1.5.0 to 1.44.0, sdk/trace.NewTracerProvider
│                        │      │                   emits a TracerProvider created internal Info-level
│                        │      │                   diagnostic event whose MarshalLog implementations
│                        │      │                   recursively include span processor, exporter, and client
│                        │      │                   configuration. Applications that call otel.SetLogger to
│                        │      │                   enable OpenTelemetry internal Info logging can therefore
│                        │      │                   record OTLP gRPC and HTTP collector endpoints, the OTLP
│                        │      │                   HTTP Insecure flag, and complete Zipkin collector URLs. A
│                        │      │                   person or system with access to those logs can learn
│                        │      │                   internal collector topology and can recover credentials or
│                        │      │                   tokens embedded in Zipkin URL user information or query
│                        │      │                   strings. The default OpenTelemetry logger does not emit the
│                        │      │                    event, and this path does not log OTLP authentication
│                        │      │                   headers, TLS key material, or span payloads. This issue is
│                        │      │                   fixed in version 1.45.0. 
│                        │      ├ Severity        : LOW 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-200
│                        │      │                  CWE-532
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 1 
│                        │      │                  ├ ghsa  : 1 
│                        │      │                  ╰ redhat: 1 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:L
│                        │      │                  │        │            /VI:N/VA:N/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:
│                        │      │                           │           N/A:N 
│                        │      │                           ╰ V3Score : 3.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-81870       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-81870              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/3a
│                        │      │                  1412d2b3bc4e4231fbeac2ed42117ae541bb38                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/pull/8438
│                        │      │                                                                              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/exporters/zipkin/v1.45.0                                
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.45.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-8wmf-6v46-5gfg                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-16T20:17:32.733Z 
│                        │      ╰ LastModifiedDate: 2026-09-30T17:51:56.193Z 
│                        ├ [2]  ╭ VulnerabilityID : CVE-2026-128085 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-q7gw-24fr-5p69
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/sdk 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      │                  ╰ UID : 277166de3ba7e4b9 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.47.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:8db9f581cbce600476dee05fc3a4f618d363946277539a392e5e
│                        │      │                   1c4ad4cf5e46 
│                        │      ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │      │                   go.opentelemetry.io/otel/sdk/log:
│                        │      │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │      │                    Service via attribute truncation bypass using Unicode
│                        │      │                   replacement characters 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │      │                   version 1.35.0 until version 1.47.0, the
│                        │      │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │      │                    truncation paths in sdk/internal/attrnorm,
│                        │      │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │      │                   valid U+FFFD replacement characters. This is a distinct
│                        │      │                   incomplete-fix defect in the replacement truncation code
│                        │      │                   introduced by the remediation for CVE-2026-81869. Values
│                        │      │                   composed of or dominated by those characters can therefore
│                        │      │                   exceed the configured character and memory bound in span,
│                        │      │                   log-record, and auto-instrumentation trace attributes.
│                        │      │                   Attacker-controlled telemetry attributes can increase
│                        │      │                   retained memory and pipeline pressure, while
│                        │      │                   confidentiality and integrity are not affected. This issue
│                        │      │                   is fixed in version 1.47.0. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-135
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ ghsa  : 2 
│                        │      │                  ╰ redhat: 2 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                  │        │           N/A:L 
│                        │      │                  │        ╰ V3Score : 5.3 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:L 
│                        │      │                           ╰ V3Score : 5.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-128085      
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-128085             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/01
│                        │      │                  7b08c7f1018b619991aaf6b2299d4beb9da1d3                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/log/v1.47.0                                         
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.47.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/trace/v1.47.0                                           
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-q7gw-24fr-5p69                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │      ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [3]  ╭ VulnerabilityID : CVE-2026-81870 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-8wmf-6v46-5gfg
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/sdk 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      │                  ╰ UID : 277166de3ba7e4b9 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.45.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-81870 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:2239419fa254dfa3562383a60edb784601eac12b288cfa11d5f9
│                        │      │                   89e67af1c5fa 
│                        │      ├ Title           : github.com/open-telemetry/opentelemetry-go:
│                        │      │                   OpenTelemetry-Go: Information disclosure via exporter
│                        │      │                   configuration logging 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From version 1.5.0 to 1.44.0, sdk/trace.NewTracerProvider
│                        │      │                   emits a TracerProvider created internal Info-level
│                        │      │                   diagnostic event whose MarshalLog implementations
│                        │      │                   recursively include span processor, exporter, and client
│                        │      │                   configuration. Applications that call otel.SetLogger to
│                        │      │                   enable OpenTelemetry internal Info logging can therefore
│                        │      │                   record OTLP gRPC and HTTP collector endpoints, the OTLP
│                        │      │                   HTTP Insecure flag, and complete Zipkin collector URLs. A
│                        │      │                   person or system with access to those logs can learn
│                        │      │                   internal collector topology and can recover credentials or
│                        │      │                   tokens embedded in Zipkin URL user information or query
│                        │      │                   strings. The default OpenTelemetry logger does not emit the
│                        │      │                    event, and this path does not log OTLP authentication
│                        │      │                   headers, TLS key material, or span payloads. This issue is
│                        │      │                   fixed in version 1.45.0. 
│                        │      ├ Severity        : LOW 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-200
│                        │      │                  CWE-532
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 1 
│                        │      │                  ├ ghsa  : 1 
│                        │      │                  ╰ redhat: 1 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:L
│                        │      │                  │        │            /VI:N/VA:N/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:
│                        │      │                           │           N/A:N 
│                        │      │                           ╰ V3Score : 3.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-81870       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-81870              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/3a
│                        │      │                  1412d2b3bc4e4231fbeac2ed42117ae541bb38                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/pull/8438
│                        │      │                                                                              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/exporters/zipkin/v1.45.0                                
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.45.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-8wmf-6v46-5gfg                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-16T20:17:32.733Z 
│                        │      ╰ LastModifiedDate: 2026-09-30T17:51:56.193Z 
│                        ├ [4]  ╭ VulnerabilityID : CVE-2026-128085 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-q7gw-24fr-5p69
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/trace@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/trace 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/trace@v1.44.0 
│                        │      │                  ╰ UID : 9b7de82ee18f48d 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.47.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:1f5dabcc4bb3132370d96e4807c303cde7969a1da34deeef3b38
│                        │      │                   f7084120599e 
│                        │      ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │      │                   go.opentelemetry.io/otel/sdk/log:
│                        │      │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │      │                    Service via attribute truncation bypass using Unicode
│                        │      │                   replacement characters 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │      │                   version 1.35.0 until version 1.47.0, the
│                        │      │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │      │                    truncation paths in sdk/internal/attrnorm,
│                        │      │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │      │                   valid U+FFFD replacement characters. This is a distinct
│                        │      │                   incomplete-fix defect in the replacement truncation code
│                        │      │                   introduced by the remediation for CVE-2026-81869. Values
│                        │      │                   composed of or dominated by those characters can therefore
│                        │      │                   exceed the configured character and memory bound in span,
│                        │      │                   log-record, and auto-instrumentation trace attributes.
│                        │      │                   Attacker-controlled telemetry attributes can increase
│                        │      │                   retained memory and pipeline pressure, while
│                        │      │                   confidentiality and integrity are not affected. This issue
│                        │      │                   is fixed in version 1.47.0. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-135
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ ghsa  : 2 
│                        │      │                  ╰ redhat: 2 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                  │        │           N/A:L 
│                        │      │                  │        ╰ V3Score : 5.3 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:L 
│                        │      │                           ╰ V3Score : 5.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-128085      
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-128085             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/01
│                        │      │                  7b08c7f1018b619991aaf6b2299d4beb9da1d3                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/log/v1.47.0                                         
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.47.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/trace/v1.47.0                                           
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-q7gw-24fr-5p69                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │      ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [5]  ╭ VulnerabilityID : CVE-2026-56855 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6355
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/crypto@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/crypto 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.55.0 
│                        │      │                  ╰ UID : 1234aeb93f8ed744 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.56.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56855 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:9a92c855a9e1d4cd72ed430f81a3b24253b3f2394f511977c2f4
│                        │      │                   35d97ae58c85 
│                        │      ├ Title           : golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of
│                        │      │                    Service via crafted messages 
│                        │      ├ Description     : Previously, after a channel has been established, a
│                        │      │                   malicious peer could send crafted messages that would
│                        │      │                   deadlock the entire connection. Now, we handle all RFC 4254
│                        │      │                    channel messages; global requests are handled explicitly.
│                        │      │                   Then, treat all other messages as a protocol error and tear
│                        │      │                    the connection down instead of buffering and blocking. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 2 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:L 
│                        │      │                           ╰ V3Score : 5.3 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:90424              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56855         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-56855                
│                        │      │                  https://bugzilla.redhat.com/2528050                           
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2402034           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2528050           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-11395 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56855 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://errata.almalinux.org/9/ALSA-2026-90424.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:90424                 
│                        │      │                  https://go.dev/cl/826524                                      
│                        │      │                  https://go.dev/issue/81317                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/1y3fb2np35U     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-56855.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-90424.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56855               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6355                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56855               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-02T20:17:36.397Z 
│                        │      ╰ LastModifiedDate: 2026-09-04T16:34:56.823Z 
│                        ├ [6]  ╭ VulnerabilityID : CVE-2026-78662 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6354
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/crypto@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/crypto 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.55.0 
│                        │      │                  ╰ UID : 1234aeb93f8ed744 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.56.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78662 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:0e0f2093e95576b86d949aa250bc78f1ac2fedc694efaf1b4015
│                        │      │                   24d4937974b0 
│                        │      ├ Title           : golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of
│                        │      │                    Service via channel request flooding 
│                        │      ├ Description     : Previously, a channel registered in the mux's chanList is
│                        │      │                   not usable until it is established. A malicious peer was
│                        │      │                   able flood the channel's incomingRequests, deadlocking the
│                        │      │                   entire connection. Now, we add an atomic established state,
│                        │      │                    set when a channel becomes usable. Until such a time,
│                        │      │                   handlePacket drops every packet other than the open
│                        │      │                   confirmation/failure, without blocking and without tearing
│                        │      │                   down the connection. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 2 
│                        │      │                  ╰ redhat: 2 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:L 
│                        │      │                           ╰ V3Score : 5.3 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78662    
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78662           
│                        │      │                  https://go.dev/cl/826504                                 
│                        │      │                  https://go.dev/issue/81316                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/1y3fb2np35U
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78662          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6354                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78662          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-02T20:17:37.167Z 
│                        │      ╰ LastModifiedDate: 2026-09-04T16:33:34.057Z 
│                        ├ [7]  ╭ VulnerabilityID : GO-2026-5932 
│                        │      ├ PkgID           : golang.org/x/crypto@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/crypto 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/crypto@v0.55.0 
│                        │      │                  ╰ UID : 1234aeb93f8ed744 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.58.1-0.20261009181718-2f1f834330b2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:9d6b863d9b2387ced761ba59a17f69d44a20c4131539762d8828
│                        │      │                   51c206da248f 
│                        │      ├ Title           : The golang.org/x/crypto/openpgp package is unmaintained,
│                        │      │                   unsafe by design, and has known security issues 
│                        │      ├ Description     : The golang.org/x/crypto/openpgp package is unsafe by
│                        │      │                   design, has numerous known security issues, is not
│                        │      │                   maintained, and should not be used.
│                        │      │                   
│                        │      │                   If you are required to interoperate with OpenPGP systems
│                        │      │                   and need a maintained package, consider
│                        │      │                   github.com/ProtonMail/go-crypto/openpgp which is a
│                        │      │                   maintained fork that aims to be a drop-in replacement for
│                        │      │                   this package. 
│                        │      ├ Severity        : UNKNOWN 
│                        │      ╰ References                                           
│                        │                         ────────────────────────────────────
│                        │                         https://go.dev/issue/44226          
│                        │                         https://go.dev/issue/81227          
│                        │                         https://pkg.go.dev/vuln/GO-2026-5932
│                        │                         
│                        ├ [8]  ╭ VulnerabilityID : CVE-2026-78661 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6860
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.58.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.58.0 
│                        │      │                  ╰ UID : 38cbbe66532c507c 
│                        │      ├ InstalledVersion: v0.58.0 
│                        │      ├ FixedVersion    : 0.62.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78661 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:bd9174815826fcdd00cf7d426dbb2ea13aed64d911c4a7c49ab2
│                        │      │                   a461c7194510 
│                        │      ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Denial of
│                        │      │                   Service via crafted HTML input 
│                        │      ├ Description     : When coalescing adjacent text nodes in addText and
│                        │      │                   fosterParent, appending to an existing TextNode's Data via
│                        │      │                   string concatenation (n.Data += text) reallocated and
│                        │      │                   copied the accumulated string on every token. Inputs
│                        │      │                   containing many short text runs separated by ignored end
│                        │      │                   tags (such as "a</x>") caused O(n^2) allocations and byte
│                        │      │                   copies. Accumulate coalesced text in per-node byte slices
│                        │      │                   during parsing and materialize Data strings once at the end
│                        │      │                    of parse. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-407
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 2 
│                        │      │                  ╰ redhat: 3 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78661    
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78661           
│                        │      │                  https://go.dev/cl/849365                                 
│                        │      │                  https://go.dev/issue/82224                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78661          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6860                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78661          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-27T22:18:05.93Z 
│                        │      ╰ LastModifiedDate: 2026-11-04T17:17:37.673Z 
│                        ├ [9]  ╭ VulnerabilityID : CVE-2026-78669 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6611
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.58.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.58.0 
│                        │      │                  ╰ UID : 38cbbe66532c507c 
│                        │      ├ InstalledVersion: v0.58.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78669 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:56b9133a68ecac88f0d6bdaa79c37733223f2e2e44f3521085ca
│                        │      │                   2f2eb6827ba3 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang.org/x/net/http2:
│                        │      │                   net/http: Denial of Service via excessive HTTP/2 SETTINGS
│                        │      │                   frames 
│                        │      ├ Description     : A malicious HTTP/2 peer can cause excessive CPU consumption
│                        │      │                    in the client or server by opening a large number of
│                        │      │                   streams and then sending many small SETTINGS frames
│                        │      │                   containing SETTINGS_INITIAL_WINDOW_SIZE values. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-405
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:88189              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98479              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78669         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78669                
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-88189.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98479                 
│                        │      │                  https://github.com/golang/go/issues/81742                     
│                        │      │                  https://go.dev/cl/847186                                      
│                        │      │                  https://go.dev/cl/847308                                      
│                        │      │                  https://go.dev/issue/81742                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78669.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98617.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78669               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6611                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78669               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:04.01Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.857Z 
│                        ├ [10] ╭ VulnerabilityID : CVE-2026-78659 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6603
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.58.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.58.0 
│                        │      │                  ╰ UID : 38cbbe66532c507c 
│                        │      ├ InstalledVersion: v0.58.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78659 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:caf9b8d864fe25cf82064d4986e8175560b8a1f993912159dc01
│                        │      │                   851800e96097 
│                        │      ├ Title           : net/http: golang.org/x/net/http2: golang: net/http: Denial
│                        │      │                   of Service via HTTP/2 trailer header memory exhaustion 
│                        │      ├ Description     : When "Trailer" headers are sent by a client, the HTTP
│                        │      │                   server internally uses the header values to populate the
│                        │      │                   Request.Trailer map passed to the server handler. Because
│                        │      │                   Request.Trailer is a map, each entry incurs memory
│                        │      │                   overhead. For HTTP/2 servers, a malicious client can
│                        │      │                   exploit this by sending a "Trailer" header that declares a
│                        │      │                   large number of fields, causing the server to allocate a
│                        │      │                   disproportionate amount of memory while bypassing
│                        │      │                   Server.MaxHeaderValueCount and Server.MaxHeaderBytes
│                        │      │                   limits. This exploit is not applicable for HTTP/1 servers,
│                        │      │                   which do not support multiplexing a large number of
│                        │      │                   requests over one TCP connection, and whose
│                        │      │                   Server.MaxHeaderBytes are calculated differently. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-405
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78659         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78659                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81857                     
│                        │      │                  https://go.dev/cl/847185                                      
│                        │      │                  https://go.dev/cl/847314                                      
│                        │      │                  https://go.dev/issue/81857                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78659.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-104779.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78659               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6603                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78659               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.27Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T16:35:35.9Z 
│                        ├ [11] ╭ VulnerabilityID : CVE-2026-78660 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6610
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.58.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.58.0 
│                        │      │                  ╰ UID : 38cbbe66532c507c 
│                        │      ├ InstalledVersion: v0.58.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78660 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:5a361d3c6475fc9cdb162b9e77813a9beb94a27d0dd7dd549604
│                        │      │                   d74d5c8a4717 
│                        │      ├ Title           : net/http: golang: golang.org/x/net/http2: net/http: HTTP
│                        │      │                   response smuggling via malformed HTTP/2 framing headers 
│                        │      ├ Description     : Historically, we have been rather lax about malformed
│                        │      │                   framing-related headers in our HTTP/2 implementation, as
│                        │      │                   they cannot interfere with HTTP/2 framing. However, this
│                        │      │                   makes it possible for our HTTP/2 implementation to forward
│                        │      │                   responses containing such headers to an HTTP/1 client when
│                        │      │                   acting as a reverse proxy. If the HTTP/1 client also does
│                        │      │                   not behave strictly enough, this can result in response
│                        │      │                   smuggling. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-444
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :H/A:N 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :H/A:N 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78660         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78660                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81115                     
│                        │      │                  https://go.dev/cl/835145                                      
│                        │      │                  https://go.dev/cl/836385                                      
│                        │      │                  https://go.dev/issue/81115                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78660.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-103499.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78660               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6610                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78660               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.51Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.243Z 
│                        ├ [12] ╭ VulnerabilityID : CVE-2026-78663 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6612
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.58.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.58.0 
│                        │      │                  ╰ UID : 38cbbe66532c507c 
│                        │      ├ InstalledVersion: v0.58.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78663 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:20a6bb3be2307507a767edc38b283a75ee1835c03f1ef1b0e773
│                        │      │                   090f1553db47 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang:
│                        │      │                   golang.org/x/net/http2: golang: flow control limit bypass
│                        │      │                   via double refund in HTTP/2 server 
│                        │      ├ Description     : The HTTP/2 server can refund connection-level flow control
│                        │      │                   twice for the same data: Once when a client resets a stream
│                        │      │                    (refunding data for any sent-but-unread portion of the
│                        │      │                   stream), and again when a request handler reads the
│                        │      │                   buffered data. A malicious client can exploit this to
│                        │      │                   bypass the configured connection-level flow control limit
│                        │      │                   (MaxReceiveBufferPerConnection). Total buffered data is
│                        │      │                   still limited by the concurrent stream limit and
│                        │      │                   stream-level flow control. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-675
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 2 
│                        │      │                  ├ azure  : 3 
│                        │      │                  ├ bitnami: 4 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :H/A:H 
│                        │      │                  │         ╰ V3Score : 9.1 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:L 
│                        │      │                            ╰ V3Score : 5.3 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78663         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78663                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81743                     
│                        │      │                  https://go.dev/cl/847187                                      
│                        │      │                  https://go.dev/cl/847310                                      
│                        │      │                  https://go.dev/issue/81743                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78663               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6612                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78663               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.647Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.42Z 
│                        ├ [13] ╭ VulnerabilityID : CVE-2026-97032 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6617
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.58.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.58.0 
│                        │      │                  ╰ UID : 38cbbe66532c507c 
│                        │      ├ InstalledVersion: v0.58.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97032 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:cf008e217c6923fa99741bae35102eeb76211767da4efe274248
│                        │      │                   ca7de6c6f2a5 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang:
│                        │      │                   golang.org/x/net/http2: net/http: Denial of Service via
│                        │      │                   concurrent HPACK encoder modification 
│                        │      ├ Description     : HTTP/2 servers could end up crashing due to inadvertently
│                        │      │                   modifying its HPACK encoder concurrently. This happens
│                        │      │                   because the server modifies the HPACK encoder from two
│                        │      │                   goroutines without synchronization: one uses the encoder to
│                        │      │                    encode a HEADERS frame as part of a response sent to a
│                        │      │                   client and the other modifies the encoder's table size when
│                        │      │                    handling a SETTINGS frame containing
│                        │      │                   SETTINGS_HEADER_TABLE_SIZE that a client sends. A malicious
│                        │      │                    client can repeatedly send a request while changing the
│                        │      │                   header table size to crash the server. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-362
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 3 
│                        │      │                  ├ azure  : 3 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 5.9 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-97032         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-97032                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81867                     
│                        │      │                  https://go.dev/cl/847188                                      
│                        │      │                  https://go.dev/cl/847313                                      
│                        │      │                  https://go.dev/issue/81867                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97032               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6617                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-97032               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:06.213Z 
│                        │      ╰ LastModifiedDate: 2026-10-15T16:18:24.967Z 
│                        ╰ [14] ╭ VulnerabilityID : CVE-2026-97045 
│                               ├ VendorIDs                    
│                               │                  ────────────
│                               │                  GO-2026-6866
│                               │                  
│                               ├ PkgID           : golang.org/x/net@v0.58.0 
│                               ├ PkgName         : golang.org/x/net 
│                               ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.58.0 
│                               │                  ╰ UID : 38cbbe66532c507c 
│                               ├ InstalledVersion: v0.58.0 
│                               ├ FixedVersion    : 0.62.0 
│                               ├ Status          : fixed 
│                               ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                               │                  │         427d73cc39c94286680d5 
│                               │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                               │                            47cad21b7d6ead91759cb 
│                               ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97045 
│                               ├ DataSource       ╭ ID  : govulndb 
│                               │                  ├ Name: The Go Vulnerability Database 
│                               │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                               ├ Fingerprint     : sha256:345126a36f75a6d31ea8954adb12ef0798a008c44e745aa5db0c
│                               │                   56693941fd88 
│                               ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Cross-Site
│                               │                   Scripting via improper namespace handling during HTML
│                               │                   rendering 
│                               ├ Description     : In childTextNodesAreLiteral, walking up the tree previously
│                               │                    stopped at the nearest foreign ancestor once an HTML
│                               │                   integration point was found. However, that integration
│                               │                   point may itself be a descendant of an element that was
│                               │                   foster-parented into a foreign namespace (such as <mglyph>
│                               │                   or <malignmark> fostered under <mtext>), causing a parser
│                               │                   to resolve the subtree in a different foreign namespace
│                               │                   upon re-parsing the rendered output. Continue walking the
│                               │                   full ancestor chain and verify that every transition from a
│                               │                    non-empty namespace occurs at an HTML integration point
│                               │                   before emitting literal text. 
│                               ├ Severity        : MEDIUM 
│                               ├ CweIDs                 
│                               │                  ──────
│                               │                  CWE-79
│                               │                  
│                               ├ VendorSeverity   ╭ amazon: 3 
│                               │                  ├ azure : 2 
│                               │                  ╰ redhat: 2 
│                               ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:
│                               │                           │           L/A:N 
│                               │                           ╰ V3Score : 6.1 
│                               ├ References                                                                
│                               │                  ─────────────────────────────────────────────────────────
│                               │                  https://access.redhat.com/security/cve/CVE-2026-97045    
│                               │                  https://advisory.echohq.com/cve/CVE-2026-97045           
│                               │                  https://go.dev/cl/855121                                 
│                               │                  https://go.dev/issue/82622                               
│                               │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                               │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97045          
│                               │                  https://pkg.go.dev/vuln/GO-2026-6866                     
│                               │                  https://www.cve.org/CVERecord?id=CVE-2026-97045          
│                               │                  
│                               ├ PublishedDate   : 2026-10-27T22:19:22.613Z 
│                               ╰ LastModifiedDate: 2026-11-04T17:17:38.33Z 
├ [15] ╭ Target         : usr/local/bin/k3d 
│      ├ Class          : lang-pkgs 
│      ├ Type           : gobinary 
│      ├ Packages        
│      ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2025-15558 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-p436-gjf2-799p
│                        │      │                  
│                        │      ├ PkgID           : github.com/docker/cli@v28.5.2+incompatible 
│                        │      ├ PkgName         : github.com/docker/cli 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/cli@v28.5.2%2Bincompati
│                        │      │                  │       ble 
│                        │      │                  ╰ UID : 207ecb2699a7f1fb 
│                        │      ├ InstalledVersion: v28.5.2+incompatible 
│                        │      ├ FixedVersion    : 29.2.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-15558 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:03510e71645b52c9cd7971900e948fdb0b04b422e70a91ddd67d
│                        │      │                   dbcfa3e0c4ce 
│                        │      ├ Title           : docker/cli: Docker CLI for Windows: Privilege escalation
│                        │      │                   via malicious plugin binaries 
│                        │      ├ Description     : Docker CLI for Windows searches for plugin binaries in
│                        │      │                   C:\ProgramData\Docker\cli-plugins, a directory that does
│                        │      │                   not exist by default. A low-privileged attacker can create
│                        │      │                   this directory and place malicious CLI plugin binaries
│                        │      │                   (docker-compose.exe, docker-buildx.exe, etc.) that are
│                        │      │                   executed when a victim user opens Docker Desktop or invokes
│                        │      │                    Docker CLI plugin features, and allow privilege-escalation
│                        │      │                    if the docker CLI is executed as a privileged user.
│                        │      │                   
│                        │      │                   This issue affects Docker CLI: through 29.1.5 and Windows
│                        │      │                   binaries acting as a CLI-plugin manager using the 
│                        │      │                   github.com/docker/cli/cli-plugins/manager
│                        │      │                   https://pkg.go.dev/github.com/docker/cli@v29.1.5+incompatib
│                        │      │                   le/cli-plugins/manager  package, such as Docker Compose.
│                        │      │                   This issue does not impact non-Windows binaries, and
│                        │      │                   projects not using the plugin-manager code. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-427
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ bitnami: 3 
│                        │      │                  ├ ghsa   : 3 
│                        │      │                  ├ nvd    : 3 
│                        │      │                  ╰ redhat : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:
│                        │      │                  │         │            H/VI:H/VA:H/SC:N/SI:N/SA:N/AU:N/R:U[
│                        │      │                  │         │            m 
│                        │      │                  │         ╰ V40Score : 7 
│                        │      │                  ├ ghsa    ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:P/VC:
│                        │      │                  │         │            H/VI:H/VA:H/SC:N/SI:N/SA:N 
│                        │      │                  │         ╰ V40Score : 7 
│                        │      │                  ├ nvd     ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:U/C:H/I
│                        │      │                  │         │           :H/A:H 
│                        │      │                  │         ╰ V3Score : 8 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:R/S:U/C:H/I
│                        │      │                            │           :H/A:H 
│                        │      │                            ╰ V3Score : 7.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2025-15558       
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2444574         
│                        │      │                  https://docs.docker.com/desktop/release-notes               
│                        │      │                  https://docs.docker.com/desktop/release-notes/              
│                        │      │                  https://github.com/docker/cli                               
│                        │      │                  https://github.com/docker/cli/commit/13759330b1f7e7cb0d67047
│                        │      │                  ea42c5482548ba7fa                                           
│                        │      │                  https://github.com/docker/cli/pull/6713                     
│                        │      │                                                                              
│                        │      │                  https://github.com/docker/cli/security/advisories/GHSA-p436-
│                        │      │                  gjf2-799p                                                   
│                        │      │                  https://github.com/docker/compose/pull/12300                
│                        │      │                                                                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2025-15558             
│                        │      │                                                                              
│                        │      │                  https://security.access.redhat.com/data/csaf/v2/vex/2025/cve
│                        │      │                  -2025-15558.json                                            
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2025-15558             
│                        │      │                                                                              
│                        │      │                  https://www.zerodayinitiative.com/advisories/ZDI-CAN-28304  
│                        │      │                                                                              
│                        │      │                  https://www.zerodayinitiative.com/advisories/ZDI-CAN-28304/ 
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-03-04T17:16:14.763Z 
│                        │      ╰ LastModifiedDate: 2026-07-15T02:17:22.307Z 
│                        ├ [1]  ╭ VulnerabilityID : CVE-2026-85747 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-685w-q87j-wqw3
│                        │      │                  
│                        │      ├ PkgID           : github.com/docker/distribution@v2.8.3+incompatible 
│                        │      ├ PkgName         : github.com/docker/distribution 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/distribution@v2.8.3%2Bi
│                        │      │                  │       ncompatible 
│                        │      │                  ╰ UID : a755abf9a4eac1cd 
│                        │      ├ InstalledVersion: v2.8.3+incompatible 
│                        │      ├ Status          : affected 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-85747 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:ba889e0ee328379d1c700c8660ab97c72323de11aa6cb8d99a5f
│                        │      │                   01153595ae55 
│                        │      ├ Title           : github.com/distribution/distribution: distribution:
│                        │      │                   Arbitrary container manifest substitution via missing
│                        │      │                   digest verification 
│                        │      ├ Description     : Distribution is a toolkit to pack, ship, store, and deliver
│                        │      │                    container content. Prior to 3.1.2,
│                        │      │                   registry/client.(*manifests).Get() reads a manifest
│                        │      │                   returned for a digest-pinned request and passes it to
│                        │      │                   distribution.UnmarshalManifest without hashing the body
│                        │      │                   against the requested digest, allowing a malicious or
│                        │      │                   intercepted registry response to substitute attacker-chosen
│                        │      │                    manifest content even when Docker-Content-Digest claims
│                        │      │                   the requested value. The bundled pull-through proxy in
│                        │      │                   registry/proxy/proxymanifeststore.go can cache and re-serve
│                        │      │                    the substituted manifest. This issue is fixed in version
│                        │      │                   3.1.2. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-354
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ bitnami: 2 
│                        │      │                  ├ ghsa   : 2 
│                        │      │                  ╰ redhat : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:N/I
│                        │      │                  │         │           :H/A:N 
│                        │      │                  │         ╰ V3Score : 6.8 
│                        │      │                  ├ ghsa    ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:N/I
│                        │      │                  │         │           :H/A:N 
│                        │      │                  │         ╰ V3Score : 6.8 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:N/I
│                        │      │                            │           :H/A:N 
│                        │      │                            ╰ V3Score : 6.8 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-85747       
│                        │      │                  https://github.com/distribution/distribution                
│                        │      │                  https://github.com/distribution/distribution/commit/8f91c26c
│                        │      │                  8888a95a36c2357a6e30bc15d4dd76d3                            
│                        │      │                  https://github.com/distribution/distribution/commit/960439b0
│                        │      │                  9f342cdeb8f1c0e18e8c7349bdcfbf80                            
│                        │      │                  https://github.com/distribution/distribution/releases/tag/v3
│                        │      │                  .1.2                                                        
│                        │      │                  https://github.com/distribution/distribution/security/adviso
│                        │      │                  ries/GHSA-685w-q87j-wqw3                                    
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-85747             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-85747             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-13T19:21:02.1Z 
│                        │      ╰ LastModifiedDate: 2026-10-18T14:16:56.91Z 
│                        ├ [2]  ╭ VulnerabilityID : CVE-2026-41567 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-x86f-5xw2-fm2r
│                        │      │                  
│                        │      ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │      ├ PkgName         : github.com/docker/docker 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincomp
│                        │      │                  │       atible 
│                        │      │                  ╰ UID : 92f0c95daedf9834 
│                        │      ├ InstalledVersion: v28.5.2+incompatible 
│                        │      ├ Status          : affected 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-41567 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:9cf6552f67a3ccbac5672c40e74de43f3a173ab9cfddc16ea93e
│                        │      │                   9884133f4073 
│                        │      ├ Title           : docker: Moby/Docker Engine: Arbitrary Code Execution via
│                        │      │                   malicious container image and compressed archive upload 
│                        │      ├ Description     : Moby is an open source container framework. In versions
│                        │      │                   prior to 29.5.1 and in moby/moby v2 prior to
│                        │      │                   v2.0.0-beta.14, when a compressed archive is uploaded to a
│                        │      │                   container via `PUT /containers/{id}/archive` or piped
│                        │      │                   through `docker cp -`, the daemon resolves decompression
│                        │      │                   binaries (such as `xz` or `unpigz`) from the container's
│                        │      │                   filesystem rather than the host's due to incorrect ordering
│                        │      │                    of operations. A malicious container image containing a
│                        │      │                   trojanized decompression binary can achieve arbitrary code
│                        │      │                   execution with full daemon privileges, including host root
│                        │      │                   UID and unrestricted capabilities, when a user uploads a
│                        │      │                   compressed (xz or gzip) archive into that container. This
│                        │      │                   issue is fixed in Docker Engine 29.5.1 and moby/moby
│                        │      │                   v2.0.0-beta.14. Workarounds include only running containers
│                        │      │                    from trusted images, using authorization plugins to
│                        │      │                   restrict access to the `PUT /containers/{id}/archive`
│                        │      │                   endpoint, and avoiding piping compressed archives into
│                        │      │                   containers created from untrusted images 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-427
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ ghsa       : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:
│                        │      │                  │        │           H/A:N 
│                        │      │                  │        ╰ V3Score : 7.2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:H/I:
│                        │      │                           │           H/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:37387            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41030            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42852            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:44622            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51057            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:97229            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:97562            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-41567       
│                        │      │                  https://bugzilla.redhat.com/2485356                         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467822         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2485356         
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3381
│                        │      │                  1                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-4156
│                        │      │                  7                                                           
│                        │      │                  https://errata.almalinux.org/10/ALSA-2026-97229.html        
│                        │      │                                                                              
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:97562               
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/moby                                
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/moby/security/advisories/GHSA-x86f-5
│                        │      │                  xw2-fm2r                                                    
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-41567.html            
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-97562.html        
│                        │      │                                                                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-41567             
│                        │      │                                                                              
│                        │      │                  https://security.access.redhat.com/data/csaf/v2/vex/2026/cve
│                        │      │                  -2026-41567.json                                            
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-41567             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-06-05T02:17:13.817Z 
│                        │      ╰ LastModifiedDate: 2026-09-09T13:19:53.313Z 
│                        ├ [3]  ╭ VulnerabilityID : CVE-2026-42306 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-rg2x-37c3-w2rh
│                        │      │                  
│                        │      ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │      ├ PkgName         : github.com/docker/docker 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincomp
│                        │      │                  │       atible 
│                        │      │                  ╰ UID : 92f0c95daedf9834 
│                        │      ├ InstalledVersion: v28.5.2+incompatible 
│                        │      ├ Status          : affected 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-42306 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:db29ef2c94de856f9931a50a522adc7cf0bd52c2f1bf2dfc41c5
│                        │      │                   aa5f95240e4d 
│                        │      ├ Title           : github.com/docker/docker: github.com/moby/moby: Moby
│                        │      │                   container framework: Host file overwrite via race condition
│                        │      │                    in docker cp mount setup 
│                        │      ├ Description     : Moby is an open source container framework. In Docker
│                        │      │                   Engine prior to version 29.5.1, Docker Daemon versions
│                        │      │                   28.5.2 and prior, and Moby Daemon prior to version
│                        │      │                   2.0.0-beta.14, a race condition during docker cp mount
│                        │      │                   setup allows a malicious container to redirect a bind mount
│                        │      │                    target to an arbitrary host path, potentially overwriting
│                        │      │                   host files or causing denial of service. This issue has
│                        │      │                   been patched in Docker Engine version 29.5.1 and Moby
│                        │      │                   Daemon version 2.0.0-beta.14. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-61 
│                        │      │                  CWE-367
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ ghsa  : 3 
│                        │      │                  ├ nvd   : 3 
│                        │      │                  ├ photon: 3 
│                        │      │                  ╰ redhat: 3 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:
│                        │      │                  │        │           H/A:H 
│                        │      │                  │        ╰ V3Score : 7.2 
│                        │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:
│                        │      │                  │        │           H/A:H 
│                        │      │                  │        ╰ V3Score : 7.2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:
│                        │      │                           │           H/A:H 
│                        │      │                           ╰ V3Score : 7.2 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-42306       
│                        │      │                  https://github.com/moby/moby                                
│                        │      │                  https://github.com/moby/moby/security/advisories/GHSA-rg2x-3
│                        │      │                  7c3-w2rh                                                    
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-42306             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-42306             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-06-12T19:16:27.49Z 
│                        │      ╰ LastModifiedDate: 2026-06-17T10:47:39.96Z 
│                        ├ [4]  ╭ VulnerabilityID : CVE-2026-33997 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-pxq6-2prw-chj9
│                        │      │                  
│                        │      ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │      ├ PkgName         : github.com/docker/docker 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincomp
│                        │      │                  │       atible 
│                        │      │                  ╰ UID : 92f0c95daedf9834 
│                        │      ├ InstalledVersion: v28.5.2+incompatible 
│                        │      ├ FixedVersion    : 29.3.1 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-33997 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:722075966a35eed1ff8ccffe5bf3a748f511b9d9acb8872042fd
│                        │      │                   3ddb3aeb7320 
│                        │      ├ Title           : moby: docker: github.com/moby/moby: Moby: Privilege
│                        │      │                   validation bypass during plugin installation 
│                        │      ├ Description     : Moby is an open source container framework. Prior to
│                        │      │                   version 29.3.1, a security vulnerability has been detected
│                        │      │                   that allows plugins privilege validation to be bypassed
│                        │      │                   during docker plugin install. Due to an error in the
│                        │      │                   daemon's privilege comparison logic, the daemon may
│                        │      │                   incorrectly accept a privilege set that differs from the
│                        │      │                   one approved by the user. Plugins that request exactly one
│                        │      │                   privilege are also affected, because no comparison is
│                        │      │                   performed at all. This issue has been patched in version
│                        │      │                   29.3.1. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-193
│                        │      │                  CWE-266
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 2 
│                        │      │                  ├ ghsa  : 2 
│                        │      │                  ├ nvd   : 3 
│                        │      │                  ├ photon: 3 
│                        │      │                  ╰ redhat: 3 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:
│                        │      │                  │        │           H/A:N 
│                        │      │                  │        ╰ V3Score : 6.8 
│                        │      │                  ├ nvd    ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:
│                        │      │                  │        │           H/A:N 
│                        │      │                  │        ╰ V3Score : 8.1 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:H/UI:R/S:C/C:H/I:
│                        │      │                           │           H/A:H 
│                        │      │                           ╰ V3Score : 8.4 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:21769            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:22347            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:23345            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-33997       
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2453277         
│                        │      │                  https://docs.docker.com/engine/extend/legacy_plugins        
│                        │      │                  https://github.com/moby/moby                                
│                        │      │                  https://github.com/moby/moby/commit/f4d6f25bf0c3fa12d4968320
│                        │      │                  a45685947756a22a                                            
│                        │      │                  https://github.com/moby/moby/releases/tag/docker-v29.3.1    
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/moby/security/advisories/GHSA-pxq6-2
│                        │      │                  prw-chj9                                                    
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-33997             
│                        │      │                                                                              
│                        │      │                  https://security.access.redhat.com/data/csaf/v2/vex/2026/cve
│                        │      │                  -2026-33997.json                                            
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-33997             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-03-31T03:15:57.523Z 
│                        │      ╰ LastModifiedDate: 2026-09-09T13:19:32.963Z 
│                        ├ [5]  ╭ VulnerabilityID : CVE-2026-41568 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-vp62-88p7-qqf5
│                        │      │                  
│                        │      ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │      ├ PkgName         : github.com/docker/docker 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincomp
│                        │      │                  │       atible 
│                        │      │                  ╰ UID : 92f0c95daedf9834 
│                        │      ├ InstalledVersion: v28.5.2+incompatible 
│                        │      ├ Status          : affected 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-41568 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:cf042d0bf8534ef7dcb3c1e9c74ead2834813af18ad186c7ca16
│                        │      │                   75bfb341f6e1 
│                        │      ├ Title           : github.com/docker/docker: github.com/moby/moby: Moby:
│                        │      │                   Denial of Service via race condition in docker cp mount
│                        │      │                   setup 
│                        │      ├ Description     : Moby is an open source container framework. In Docker
│                        │      │                   Engine prior to version 29.5.1, Docker Daemon versions
│                        │      │                   28.5.2 and prior, and Moby Daemon prior to version
│                        │      │                   2.0.0-beta.14, a race condition during docker cp mount
│                        │      │                   setup allows a malicious container to create empty files or
│                        │      │                    directories at arbitrary absolute paths on the host
│                        │      │                   filesystem. This issue has been patched in Docker Engine
│                        │      │                   version 29.5.1 and Moby Daemon version 2.0.0-beta.14. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-81 
│                        │      │                  CWE-367
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ ghsa  : 2 
│                        │      │                  ╰ redhat: 1 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:
│                        │      │                  │        │           L/A:H 
│                        │      │                  │        ╰ V3Score : 6 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:C/C:N/I:
│                        │      │                           │           L/A:L 
│                        │      │                           ╰ V3Score : 3.9 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-41568       
│                        │      │                  https://github.com/moby/moby                                
│                        │      │                  https://github.com/moby/moby/security/advisories/GHSA-vp62-8
│                        │      │                  8p7-qqf5                                                    
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-41568             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-41568             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-06-12T19:16:26.907Z 
│                        │      ╰ LastModifiedDate: 2026-06-17T10:46:51.787Z 
│                        ├ [6]  ╭ VulnerabilityID : CVE-2026-92542 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-6m9p-4h64-m6vh
│                        │      │                  
│                        │      ├ PkgID           : github.com/docker/docker@v28.5.2+incompatible 
│                        │      ├ PkgName         : github.com/docker/docker 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/docker/docker@v28.5.2%2Bincomp
│                        │      │                  │       atible 
│                        │      │                  ╰ UID : 92f0c95daedf9834 
│                        │      ├ InstalledVersion: v28.5.2+incompatible 
│                        │      ├ FixedVersion    : 25.0.19-0.20260930191804-250d0dd1b699 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-92542 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:b20bda6b4a9dd1394f592e27a716866ef684bc19926d85992bb0
│                        │      │                   43cc085e90a6 
│                        │      ├ Title           : github.com/moby/moby: Moby: Unauthorized traffic injection
│                        │      │                   via forged VXLAN datagrams 
│                        │      ├ Description     : The firewall rules which mark VXLAN datagrams for
│                        │      │                   encryption indiscriminately match both authentic VXLAN
│                        │      │                   datagrams sent from the kernel and forged datagrams sent by
│                        │      │                    user processes. Any packet sent from the host network
│                        │      │                   namespace of a Linux Swarm node is encrypted with the
│                        │      │                   overlay-network IPsec parameters which meets the following
│                        │      │                   criteria:
│                        │      │                   
│                        │      │                   - UDP datagram
│                        │      │                   - Destination port is the Swarm data-path port
│                        │      │                   - Datagram starts with a VXLAN header for the VNI of an
│                        │      │                   encrypted overlay network which any running container on
│                        │      │                   the node is connected to 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-290
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 2 
│                        │      │                  ├ ghsa  : 2 
│                        │      │                  ╰ redhat: 3 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:N/PR:L/UI:N/VC:N
│                        │      │                  │        │            /VI:H/VA:H/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 6.9 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:
│                        │      │                           │           H/A:H 
│                        │      │                           ╰ V3Score : 7.1 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-92542       
│                        │      │                  https://github.com/moby/moby                                
│                        │      │                  https://github.com/moby/moby/commit/1150173bb7e8c76866125aaf
│                        │      │                  e107eb3135e8e6eb                                            
│                        │      │                  https://github.com/moby/moby/commit/250d0dd1b69942c9aa05fddd
│                        │      │                  851414d1824c0534                                            
│                        │      │                  https://github.com/moby/moby/commit/7661845b294b7dc0dcfda5b7
│                        │      │                  55cd99a65ef511b8                                            
│                        │      │                  https://github.com/moby/moby/releases/tag/docker-v29.8.2    
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/moby/security/advisories/GHSA-6m9p-4
│                        │      │                  h64-m6vh                                                    
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-92542             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-92542             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-07T17:17:02.58Z 
│                        │      ╰ LastModifiedDate: 2026-10-08T20:46:35.26Z 
│                        ├ [7]  ╭ VulnerabilityID : CVE-2026-63209 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-259r-337f-4rfw
│                        │      │                  
│                        │      ├ PkgID           : github.com/klauspost/compress@v1.18.6 
│                        │      ├ PkgName         : github.com/klauspost/compress 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/klauspost/compress@v1.18.6 
│                        │      │                  ╰ UID : 37f749e8543578ac 
│                        │      ├ InstalledVersion: v1.18.6 
│                        │      ├ FixedVersion    : 1.18.7 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-63209 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:5fc4da6fa80e104d1ca4190d06c8264f86899f04f86471793f06
│                        │      │                   4e3c211ab493 
│                        │      ├ Title           : github.com/klauspost/compress: klauspost/compress: Denial
│                        │      │                   of Service via integer overflow in dictionary processing 
│                        │      ├ Description     : compress provides various compression algorithms. Prior to
│                        │      │                   version 1.18.7, a signed integer overflow vulnerability in
│                        │      │                   s2.NewDict() allows an attacker to bypass repeat index
│                        │      │                   validation by supplying a dictionary with a uvarint-encoded
│                        │      │                    repeat value exceeding MaxInt64. When Dict.Encode() is
│                        │      │                   subsequently called, the overflowed negative repeat value
│                        │      │                   causes an out-of-bounds memory access via unsafe.Pointer
│                        │      │                   arithmetic, crashing the process with SIGSEGV. This issue
│                        │      │                   has been patched in version 1.18.7. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-190
│                        │      │                  CWE-787
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ ghsa  : 3 
│                        │      │                  ╰ redhat: 3 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                  │        │           N/A:H 
│                        │      │                  │        ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-63209       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-63209              
│                        │      │                  https://github.com/klauspost/compress                       
│                        │      │                  https://github.com/klauspost/compress/commit/539243b8823ee8f
│                        │      │                  03e49969823d57c348c917536                                   
│                        │      │                  https://github.com/klauspost/compress/commit/8668e357e776d51
│                        │      │                  52ed62f33c17f21b8690664fa                                   
│                        │      │                  https://github.com/klauspost/compress/pull/1163             
│                        │      │                                                                              
│                        │      │                  https://github.com/klauspost/compress/releases/tag/v1.18.7  
│                        │      │                                                                              
│                        │      │                  https://github.com/klauspost/compress/security/advisories/GH
│                        │      │                  SA-259r-337f-4rfw                                           
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-63209             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-63209             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-29T15:17:27.13Z 
│                        │      ╰ LastModifiedDate: 2026-09-30T19:57:08.043Z 
│                        ├ [8]  ╭ VulnerabilityID : CVE-2026-17106 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-hfg8-hc9c-6c3h
│                        │      │                  
│                        │      ├ PkgID           : github.com/moby/go-archive@v0.1.0 
│                        │      ├ PkgName         : github.com/moby/go-archive 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/moby/go-archive@v0.1.0 
│                        │      │                  ╰ UID : 42caa8f464c7c613 
│                        │      ├ InstalledVersion: v0.1.0 
│                        │      ├ FixedVersion    : 0.3.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-17106 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:2361360e27f336f391803258c07b8b717d610157b987da087e40
│                        │      │                   88fe44292486 
│                        │      ├ Title           : github.com/moby/go-archive: moby/go-archive: Arbitrary file
│                        │      │                    write via link following in tar extraction 
│                        │      ├ Description     : The tar extraction routines in moby/go-archive (Unpack,
│                        │      │                   UnpackLayer, Untar/UntarUncompressed, and the ApplyLayer
│                        │      │                   helpers) do not confine filesystem operations to the
│                        │      │                   destination directory. The extractor decides where each
│                        │      │                   archive entry lands using lexical string checks and then
│                        │      │                   performs the filesystem operation on a path that is
│                        │      │                   resolved by the OS, so links introduced by the archive can
│                        │      │                   be followed out of the destination directory. An attacker
│                        │      │                   who controls the contents of an archive can create or
│                        │      │                   overwrite files at arbitrary paths writable by the
│                        │      │                   extracting process. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                 
│                        │      │                  ──────
│                        │      │                  CWE-59
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ ghsa       : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:
│                        │      │                  │         │            H/VI:H/VA:H/SC:N/SI:N/SA:N 
│                        │      │                  │         ╰ V40Score : 7.1 
│                        │      │                  ├ ghsa    ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:N/UI:A/VC:
│                        │      │                  │         │            H/VI:H/VA:H/SC:N/SI:N/SA:N 
│                        │      │                  │         ╰ V40Score : 7.1 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I
│                        │      │                            │           :H/A:H 
│                        │      │                            ╰ V3Score : 7.8 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:69961            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98554            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-17106       
│                        │      │                  https://bugzilla.redhat.com/2515815                         
│                        │      │                  https://bugzilla.redhat.com/2515820                         
│                        │      │                  https://bugzilla.redhat.com/2515827                         
│                        │      │                  https://bugzilla.redhat.com/2515838                         
│                        │      │                  https://bugzilla.redhat.com/2515839                         
│                        │      │                  https://bugzilla.redhat.com/2515840                         
│                        │      │                  https://bugzilla.redhat.com/2518147                         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2480684         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2508234         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515840         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2518147         
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-1710
│                        │      │                  6                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-1973
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3381
│                        │      │                  8                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3983
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  3                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  8                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  9                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5686
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5686
│                        │      │                  2                                                           
│                        │      │                  https://docs.docker.com/desktop/release-notes/#4860         
│                        │      │                                                                              
│                        │      │                  https://docs.docker.com/engine/release-notes/29/#2970       
│                        │      │                                                                              
│                        │      │                  https://errata.almalinux.org/10/ALSA-2026-98554.html        
│                        │      │                                                                              
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:69961               
│                        │      │                                                                              
│                        │      │                  https://github.com/bikini/exploitarium/tree/main/docker-cp-c
│                        │      │                  opyout-destination-escape                                   
│                        │      │                  https://github.com/docker/cli/releases/tag/v29.7.0          
│                        │      │                                                                              
│                        │      │                  https://github.com/docker/compose/releases/tag/v5.4.0       
│                        │      │                                                                              
│                        │      │                  https://github.com/docker/sbx-releases/releases/tag/v0.38.0 
│                        │      │                                                                              
│                        │      │                  https://github.com/masasron/CopyEscape-CVE-2026-17106       
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/go-archive                          
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/go-archive/releases/tag/v0.3.0      
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/go-archive/security/advisories/GHSA-
│                        │      │                  hfg8-hc9c-6c3h                                              
│                        │      │                  https://github.com/moby/moby/issues/52948                   
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/moby/releases/tag/docker-v29.7.0    
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-17106.html            
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98554.html        
│                        │      │                                                                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-17106             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-17106             
│                        │      │                                                                              
│                        │      │                  https://www.imperva.com/blog/copyescape-taking-over-docker-h
│                        │      │                  osts-with-docker-cp                                         
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-18T19:16:45.03Z 
│                        │      ╰ LastModifiedDate: 2026-08-28T15:29:44.967Z 
│                        ├ [9]  ╭ VulnerabilityID : CVE-2026-61801 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-mjcv-p78q-w5fw
│                        │      │                  
│                        │      ├ PkgID           : github.com/moby/sys/user@v0.4.0 
│                        │      ├ PkgName         : github.com/moby/sys/user 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/github.com/moby/sys/user@v0.4.0 
│                        │      │                  ╰ UID : 958791733da60e25 
│                        │      ├ InstalledVersion: v0.4.0 
│                        │      ├ FixedVersion    : 0.4.1 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-61801 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:f9a604e4dec88669accac854cd0700359582cf9223b0197aa198
│                        │      │                   8bc396df7c4f 
│                        │      ├ Title           : github.com/moby/sys/user: moby/sys/user: Denial of Service
│                        │      │                   via crafted user or group database files 
│                        │      ├ Description     : The `github.com/moby/sys/user` package provides Go
│                        │      │                   utilities for parsing and looking up entries in Unix-style
│                        │      │                   user and group database files. Versions before 0.4.1 do not
│                        │      │                    sufficiently limit entries when parsing `/etc/passwd`- or
│                        │      │                   `/etc/group`-style files, allowing an attacker who can
│                        │      │                   supply a specially crafted file to cause excessive memory
│                        │      │                   consumption and potentially terminate the affected process
│                        │      │                   due to an out-of-memory condition. This issue is patched in
│                        │      │                    version 0.4.1. As a workaround, avoid parsing
│                        │      │                   attacker-controlled user or group database files, or
│                        │      │                   validate and limit untrusted input before parsing it. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-400
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 2 
│                        │      │                  ├ ghsa  : 2 
│                        │      │                  ├ redhat: 2 
│                        │      │                  ╰ ubuntu: 2 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:
│                        │      │                  │        │           N/A:H 
│                        │      │                  │        ╰ V3Score : 5.5 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 5.5 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-61801       
│                        │      │                  https://github.com/moby/sys                                 
│                        │      │                  https://github.com/moby/sys/commit/85a71bbe1faa36c552a960e6a
│                        │      │                  5f3d0cfb632fbbe                                             
│                        │      │                  https://github.com/moby/sys/pull/221                        
│                        │      │                                                                              
│                        │      │                  https://github.com/moby/sys/security/advisories/GHSA-mjcv-p7
│                        │      │                  8q-w5fw                                                     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-61801             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-61801             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T17:17:17.433Z 
│                        │      ╰ LastModifiedDate: 2026-10-08T21:35:53.89Z 
│                        ├ [10] ╭ VulnerabilityID : CVE-2026-81870 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-8wmf-6v46-5gfg
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/exporters/otlp/otlptrace@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/exporters/otlp/otlptrace 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/exporters/otlp/o
│                        │      │                  │       tlptrace@v1.44.0 
│                        │      │                  ╰ UID : 5e328b57c5bbf2fb 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.45.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-81870 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:b2beb3b77708984a653db1b9d2bbf55948b06639d6be7cc0214d
│                        │      │                   536a2e450e7b 
│                        │      ├ Title           : github.com/open-telemetry/opentelemetry-go:
│                        │      │                   OpenTelemetry-Go: Information disclosure via exporter
│                        │      │                   configuration logging 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From version 1.5.0 to 1.44.0, sdk/trace.NewTracerProvider
│                        │      │                   emits a TracerProvider created internal Info-level
│                        │      │                   diagnostic event whose MarshalLog implementations
│                        │      │                   recursively include span processor, exporter, and client
│                        │      │                   configuration. Applications that call otel.SetLogger to
│                        │      │                   enable OpenTelemetry internal Info logging can therefore
│                        │      │                   record OTLP gRPC and HTTP collector endpoints, the OTLP
│                        │      │                   HTTP Insecure flag, and complete Zipkin collector URLs. A
│                        │      │                   person or system with access to those logs can learn
│                        │      │                   internal collector topology and can recover credentials or
│                        │      │                   tokens embedded in Zipkin URL user information or query
│                        │      │                   strings. The default OpenTelemetry logger does not emit the
│                        │      │                    event, and this path does not log OTLP authentication
│                        │      │                   headers, TLS key material, or span payloads. This issue is
│                        │      │                   fixed in version 1.45.0. 
│                        │      ├ Severity        : LOW 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-200
│                        │      │                  CWE-532
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 1 
│                        │      │                  ├ ghsa  : 1 
│                        │      │                  ╰ redhat: 1 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:L
│                        │      │                  │        │            /VI:N/VA:N/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:
│                        │      │                           │           N/A:N 
│                        │      │                           ╰ V3Score : 3.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-81870       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-81870              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/3a
│                        │      │                  1412d2b3bc4e4231fbeac2ed42117ae541bb38                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/pull/8438
│                        │      │                                                                              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/exporters/zipkin/v1.45.0                                
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.45.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-8wmf-6v46-5gfg                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-16T20:17:32.733Z 
│                        │      ╰ LastModifiedDate: 2026-09-30T17:51:56.193Z 
│                        ├ [11] ╭ VulnerabilityID : CVE-2026-81870 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-8wmf-6v46-5gfg
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptrace
│                        │      │                   grpc@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptrace
│                        │      │                   grpc 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/exporters/otlp/o
│                        │      │                  │       tlptrace/otlptracegrpc@v1.44.0 
│                        │      │                  ╰ UID : 41e1d3f02add52ee 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.45.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-81870 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:516c7de111d3ccc0555b37d2ed5bcb8f9aa2e10f812343281d42
│                        │      │                   c936b5a3f769 
│                        │      ├ Title           : github.com/open-telemetry/opentelemetry-go:
│                        │      │                   OpenTelemetry-Go: Information disclosure via exporter
│                        │      │                   configuration logging 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From version 1.5.0 to 1.44.0, sdk/trace.NewTracerProvider
│                        │      │                   emits a TracerProvider created internal Info-level
│                        │      │                   diagnostic event whose MarshalLog implementations
│                        │      │                   recursively include span processor, exporter, and client
│                        │      │                   configuration. Applications that call otel.SetLogger to
│                        │      │                   enable OpenTelemetry internal Info logging can therefore
│                        │      │                   record OTLP gRPC and HTTP collector endpoints, the OTLP
│                        │      │                   HTTP Insecure flag, and complete Zipkin collector URLs. A
│                        │      │                   person or system with access to those logs can learn
│                        │      │                   internal collector topology and can recover credentials or
│                        │      │                   tokens embedded in Zipkin URL user information or query
│                        │      │                   strings. The default OpenTelemetry logger does not emit the
│                        │      │                    event, and this path does not log OTLP authentication
│                        │      │                   headers, TLS key material, or span payloads. This issue is
│                        │      │                   fixed in version 1.45.0. 
│                        │      ├ Severity        : LOW 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-200
│                        │      │                  CWE-532
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 1 
│                        │      │                  ├ ghsa  : 1 
│                        │      │                  ╰ redhat: 1 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:L
│                        │      │                  │        │            /VI:N/VA:N/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:
│                        │      │                           │           N/A:N 
│                        │      │                           ╰ V3Score : 3.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-81870       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-81870              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/3a
│                        │      │                  1412d2b3bc4e4231fbeac2ed42117ae541bb38                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/pull/8438
│                        │      │                                                                              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/exporters/zipkin/v1.45.0                                
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.45.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-8wmf-6v46-5gfg                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-16T20:17:32.733Z 
│                        │      ╰ LastModifiedDate: 2026-09-30T17:51:56.193Z 
│                        ├ [12] ╭ VulnerabilityID : CVE-2026-128085 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-q7gw-24fr-5p69
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/sdk 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      │                  ╰ UID : 6c9c64d16836432a 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.47.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:5d6b5676d365c47166ef5124aa09e9e53f03d1a31223302dbfcf
│                        │      │                   1a5ba0039fdb 
│                        │      ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │      │                   go.opentelemetry.io/otel/sdk/log:
│                        │      │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │      │                    Service via attribute truncation bypass using Unicode
│                        │      │                   replacement characters 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │      │                   version 1.35.0 until version 1.47.0, the
│                        │      │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │      │                    truncation paths in sdk/internal/attrnorm,
│                        │      │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │      │                   valid U+FFFD replacement characters. This is a distinct
│                        │      │                   incomplete-fix defect in the replacement truncation code
│                        │      │                   introduced by the remediation for CVE-2026-81869. Values
│                        │      │                   composed of or dominated by those characters can therefore
│                        │      │                   exceed the configured character and memory bound in span,
│                        │      │                   log-record, and auto-instrumentation trace attributes.
│                        │      │                   Attacker-controlled telemetry attributes can increase
│                        │      │                   retained memory and pipeline pressure, while
│                        │      │                   confidentiality and integrity are not affected. This issue
│                        │      │                   is fixed in version 1.47.0. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-135
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ ghsa  : 2 
│                        │      │                  ╰ redhat: 2 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                  │        │           N/A:L 
│                        │      │                  │        ╰ V3Score : 5.3 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:L 
│                        │      │                           ╰ V3Score : 5.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-128085      
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-128085             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/01
│                        │      │                  7b08c7f1018b619991aaf6b2299d4beb9da1d3                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/log/v1.47.0                                         
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.47.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/trace/v1.47.0                                           
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-q7gw-24fr-5p69                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │      ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [13] ╭ VulnerabilityID : CVE-2026-81870 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-8wmf-6v46-5gfg
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/sdk 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/sdk@v1.44.0 
│                        │      │                  ╰ UID : 6c9c64d16836432a 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.45.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-81870 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:f3600679ac02746e617c353eb413759addd35cda28b8deda764d
│                        │      │                   2598145ba407 
│                        │      ├ Title           : github.com/open-telemetry/opentelemetry-go:
│                        │      │                   OpenTelemetry-Go: Information disclosure via exporter
│                        │      │                   configuration logging 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From version 1.5.0 to 1.44.0, sdk/trace.NewTracerProvider
│                        │      │                   emits a TracerProvider created internal Info-level
│                        │      │                   diagnostic event whose MarshalLog implementations
│                        │      │                   recursively include span processor, exporter, and client
│                        │      │                   configuration. Applications that call otel.SetLogger to
│                        │      │                   enable OpenTelemetry internal Info logging can therefore
│                        │      │                   record OTLP gRPC and HTTP collector endpoints, the OTLP
│                        │      │                   HTTP Insecure flag, and complete Zipkin collector URLs. A
│                        │      │                   person or system with access to those logs can learn
│                        │      │                   internal collector topology and can recover credentials or
│                        │      │                   tokens embedded in Zipkin URL user information or query
│                        │      │                   strings. The default OpenTelemetry logger does not emit the
│                        │      │                    event, and this path does not log OTLP authentication
│                        │      │                   headers, TLS key material, or span payloads. This issue is
│                        │      │                   fixed in version 1.45.0. 
│                        │      ├ Severity        : LOW 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-200
│                        │      │                  CWE-532
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 1 
│                        │      │                  ├ ghsa  : 1 
│                        │      │                  ╰ redhat: 1 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:L/AC:L/AT:P/PR:L/UI:N/VC:L
│                        │      │                  │        │            /VI:N/VA:N/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 2 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:L/I:
│                        │      │                           │           N/A:N 
│                        │      │                           ╰ V3Score : 3.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-81870       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-81870              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/3a
│                        │      │                  1412d2b3bc4e4231fbeac2ed42117ae541bb38                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/pull/8438
│                        │      │                                                                              
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/exporters/zipkin/v1.45.0                                
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.45.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-8wmf-6v46-5gfg                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-81870             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-16T20:17:32.733Z 
│                        │      ╰ LastModifiedDate: 2026-09-30T17:51:56.193Z 
│                        ├ [14] ╭ VulnerabilityID : CVE-2026-128085 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-q7gw-24fr-5p69
│                        │      │                  
│                        │      ├ PkgID           : go.opentelemetry.io/otel/trace@v1.44.0 
│                        │      ├ PkgName         : go.opentelemetry.io/otel/trace 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/go.opentelemetry.io/otel/trace@v1.44.0 
│                        │      │                  ╰ UID : 3addf9312e38467e 
│                        │      ├ InstalledVersion: v1.44.0 
│                        │      ├ FixedVersion    : 1.47.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-128085 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:67c548f02ef8113b29bc34bceb50adc7b0c8386a995e36dada18
│                        │      │                   8bf12b2840bb 
│                        │      ├ Title           : go.opentelemetry.io/otel/sdk:
│                        │      │                   go.opentelemetry.io/otel/sdk/log:
│                        │      │                   go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denial of
│                        │      │                    Service via attribute truncation bypass using Unicode
│                        │      │                   replacement characters 
│                        │      ├ Description     : OpenTelemetry-Go is the Go implementation of OpenTelemetry.
│                        │      │                    From SDK version 1.33.0, SDK log version 0.9.0, and trace
│                        │      │                   version 1.35.0 until version 1.47.0, the
│                        │      │                   AttributeValueLengthLimit and WithAttributeValueLengthLimit
│                        │      │                    truncation paths in sdk/internal/attrnorm,
│                        │      │                   sdk/log/internal/attrnorm, and trace/auto.go do not count
│                        │      │                   valid U+FFFD replacement characters. This is a distinct
│                        │      │                   incomplete-fix defect in the replacement truncation code
│                        │      │                   introduced by the remediation for CVE-2026-81869. Values
│                        │      │                   composed of or dominated by those characters can therefore
│                        │      │                   exceed the configured character and memory bound in span,
│                        │      │                   log-record, and auto-instrumentation trace attributes.
│                        │      │                   Attacker-controlled telemetry attributes can increase
│                        │      │                   retained memory and pipeline pressure, while
│                        │      │                   confidentiality and integrity are not affected. This issue
│                        │      │                   is fixed in version 1.47.0. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-135
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ ghsa  : 2 
│                        │      │                  ╰ redhat: 2 
│                        │      ├ CVSS             ╭ ghsa   ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                  │        │           N/A:L 
│                        │      │                  │        ╰ V3Score : 5.3 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:L 
│                        │      │                           ╰ V3Score : 5.3 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-128085      
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-128085             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go          
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/commit/01
│                        │      │                  7b08c7f1018b619991aaf6b2299d4beb9da1d3                      
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/log/v1.47.0                                         
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/sdk/v1.47.0                                             
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/releases/
│                        │      │                  tag/trace/v1.47.0                                           
│                        │      │                  https://github.com/open-telemetry/opentelemetry-go/security/
│                        │      │                  advisories/GHSA-q7gw-24fr-5p69                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-128085            
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-11-13T19:19:31.193Z 
│                        │      ╰ LastModifiedDate: 2026-11-18T05:19:02.727Z 
│                        ├ [15] ╭ VulnerabilityID : CVE-2026-56864 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6180
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/mod@v0.36.0 
│                        │      ├ PkgName         : golang.org/x/mod 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/mod@v0.36.0 
│                        │      │                  ╰ UID : 19d487a996824e80 
│                        │      ├ InstalledVersion: v0.36.0 
│                        │      ├ FixedVersion    : 0.40.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56864 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:e9f2d9f3d8e801ab339b5a388b03c86aa700500f903411722f6c
│                        │      │                   a262da2c6810 
│                        │      ├ Title           : golang.org/x/mod/sumdb: golang.org/x/mod/sumdb: Integrity
│                        │      │                   bypass via malicious GOSUMDB 
│                        │      ├ Description     : A malicious GOSUMDB was capable of serving arbitrary module
│                        │      │                    content not contained within the transparency log. This
│                        │      │                   attack allows for a coordinating GOPROXY and GOSUMDB to
│                        │      │                   serve a client malicious module content that cannot be
│                        │      │                   detected by evaluating the transparency log. In order to
│                        │      │                   determine if you have been affected:   rm -r go.sum
│                        │      │                   go.work.sum vendor/ && go mod tidy 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-347
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon : 3 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ├ photon : 3 
│                        │      │                  ╰ redhat : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I
│                        │      │                  │         │           :N/A:N 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I
│                        │      │                            │           :H/A:N 
│                        │      │                            ╰ V3Score : 8.1 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56864    
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-56864           
│                        │      │                  https://go.dev/cl/815000                                 
│                        │      │                  https://go.dev/cl/815020                                 
│                        │      │                  https://go.dev/issue/80745                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56864          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6180                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56864          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:22.677Z 
│                        │      ╰ LastModifiedDate: 2026-09-03T16:37:52.17Z 
│                        ├ [16] ╭ VulnerabilityID : CVE-2026-56865 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6179
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/mod@v0.36.0 
│                        │      ├ PkgName         : golang.org/x/mod 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/mod@v0.36.0 
│                        │      │                  ╰ UID : 19d487a996824e80 
│                        │      ├ InstalledVersion: v0.36.0 
│                        │      ├ FixedVersion    : 0.40.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56865 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:646e95664638b20adfa3dc9ac81b55b6ca722bba62ea0069f60f
│                        │      │                   dd66cf926484 
│                        │      ├ Title           : golang.org/x/mod/sumdb/tlog: golang.org/x/mod/sumdb/tlog:
│                        │      │                   Supply chain compromise via transparency log tile
│                        │      │                   verification bypass 
│                        │      ├ Description     : A malicious GOPROXY was previously capable of forging up to
│                        │      │                    two sumdb tiles that allow for a requested module to
│                        │      │                   bypass the GOSUMDB check and persist attacker-controlled
│                        │      │                   module content to a local Go module cache. This attack
│                        │      │                   allows for a malicious GOPROXY to serve malicious module
│                        │      │                   content that cannot be detected by evaluating the
│                        │      │                   transparency log. All tiles are now correctly verified
│                        │      │                   against their parents. In order to determine if you have
│                        │      │                   been affected:   rm -r go.sum go.work.sum vendor/ && go mod
│                        │      │                    tidy 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-347
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon : 3 
│                        │      │                  ├ azure  : 3 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ├ photon : 3 
│                        │      │                  ├ redhat : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:H/I
│                        │      │                  │         │           :H/A:H 
│                        │      │                  │         ╰ V3Score : 8.4 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I
│                        │      │                            │           :H/A:H 
│                        │      │                            ╰ V3Score : 8.8 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56865    
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-56865           
│                        │      │                  https://github.com/golang/go/issues/80744                
│                        │      │                  https://go.dev/cl/814960                                 
│                        │      │                  https://go.dev/cl/815020                                 
│                        │      │                  https://go.dev/issue/80744                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56865          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6179                     
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1           
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56865          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:22.797Z 
│                        │      ╰ LastModifiedDate: 2026-09-03T16:37:52.17Z 
│                        ├ [17] ╭ VulnerabilityID : CVE-2026-39821 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5026
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.57.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-39821 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:d2cd96991a7f278f9d2d59149049cc569de5aba785fc9f964b9e
│                        │      │                   cfb52303f58d 
│                        │      ├ Title           : golang.org/x/net/idna: golang: net/http:
│                        │      │                   golang.org/x/net/idna: Privilege escalation via incorrect
│                        │      │                   Punycode label processing 
│                        │      ├ Description     : The ToASCII and ToUnicode functions incorrectly accept
│                        │      │                   Punycode-encoded labels that decode to an ASCII-only label.
│                        │      │                    For example, ToUnicode("xn--example-.com") incorrectly
│                        │      │                   returns the name "example.com" rather than an error. This
│                        │      │                   behavior can lead to privilege escalation in programs using
│                        │      │                    the idna package. For example, a program which performs
│                        │      │                   privilege checks on the ASCII hostname may reject
│                        │      │                   "example.com" but permit "xn--example-.com". If that
│                        │      │                   program subsequently converts the ASCII hostname to
│                        │      │                   Unicode, it will inadvertently permits access to the
│                        │      │                   Unicode name "example.com". 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                   
│                        │      │                  ────────
│                        │      │                  CWE-1289
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 4 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 3 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:
│                        │      │                           │           H/A:N 
│                        │      │                           ╰ V3Score : 8.2 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:23262            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:23264            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:26546            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:26547            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30650            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30651            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30853            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30854            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30855            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33155            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33160            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33163            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33173            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33183            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33524            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33531            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34342            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34357            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34359            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34364            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34789            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35826            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35827            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35828            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35829            
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2507795         
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35831            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35993            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35994            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36105            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36167            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36207            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36648            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36651            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36796            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36797            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36808            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36820            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36883            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:37387            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:37435            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:37436            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:38995            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39005            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39573            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39879            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:40118            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:40262            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:40945            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41019            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41030            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41031            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41036            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41055            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41066            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41928            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41930            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42043            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42047            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42048            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42049            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42050            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42051            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42078            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42079            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42080            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42082            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42132            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42142            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42146            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42150            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42151            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42240            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42644            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42796            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42852            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:43038            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:43052            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:43692            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:44622            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:44624            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:46395            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47149            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47735            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47737            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47952            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49702            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49712            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:50300            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:50843            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51033            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51112            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51187            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51194            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51341            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:52826            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53374            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53412            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53413            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53415            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53530            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54191            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54274            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54283            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54284            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54285            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54286            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54287            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54395            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54401            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54435            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54441            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54531            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54580            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54757            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56143            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56223            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56340            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56431            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57194            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57541            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57649            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57845            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59546            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59549            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59562            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60315            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60354            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60387            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60520            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:61245            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:61253            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:62549            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:63134            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65126            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65153            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65359            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65534            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65851            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65886            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66016            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66022            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66350            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66432            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67149            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67159            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67160            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67287            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67319            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67517            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:68504            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-39821       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-39821              
│                        │      │                  https://bugzilla.redhat.com/2315719                         
│                        │      │                  https://bugzilla.redhat.com/2341751                         
│                        │      │                  https://bugzilla.redhat.com/2467820                         
│                        │      │                  https://bugzilla.redhat.com/2480756                         
│                        │      │                  https://bugzilla.redhat.com/2515815                         
│                        │      │                  https://bugzilla.redhat.com/2515820                         
│                        │      │                  https://bugzilla.redhat.com/2515827                         
│                        │      │                  https://bugzilla.redhat.com/2515838                         
│                        │      │                  https://bugzilla.redhat.com/2515839                         
│                        │      │                  https://bugzilla.redhat.com/2515840                         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2456333         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2456339         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467809         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467820         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467822         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2480756         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2484204         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515840         
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3228
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3228
│                        │      │                  1                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3381
│                        │      │                  1                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3381
│                        │      │                  8                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3982
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3982
│                        │      │                  1                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-4249
│                        │      │                  9                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-4250
│                        │      │                  4                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  3                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  8                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  9                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5686
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5686
│                        │      │                  2                                                           
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-66016.html         
│                        │      │                                                                              
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:65886               
│                        │      │                                                                              
│                        │      │                  https://go.dev/cl/767220                                    
│                        │      │                                                                              
│                        │      │                  https://go.dev/cl/796421                                    
│                        │      │                                                                              
│                        │      │                  https://go.dev/issue/78760                                  
│                        │      │                                                                              
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI   
│                        │      │                                                                              
│                        │      │                  https://groups.google.com/g/golang-announce/c/iI-mYSI0lu8   
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-39821.html            
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-97386.html        
│                        │      │                                                                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-39821             
│                        │      │                                                                              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5026                        
│                        │      │                                                                              
│                        │      │                  https://security.access.redhat.com/data/csaf/v2/vex/2026/cve
│                        │      │                  -2026-39821.json                                            
│                        │      │                  https://ubuntu.com/security/notices/USN-8416-1              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8883-1              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8883-2              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8900-1              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8914-1              
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-39821             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-05-22T16:16:20.41Z 
│                        │      ╰ LastModifiedDate: 2026-11-23T21:17:03.49Z 
│                        ├ [18] ╭ VulnerabilityID : CVE-2026-46600 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5942
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.56.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-46600 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:06e1e6518f8bb3a4b77a2ad70512b48389260c9d898523b55c69
│                        │      │                   1c04b94a21c1 
│                        │      ├ Title           : golang.org/x/net/dns/dnsmessage:
│                        │      │                   golang.org/x/net/dns/dnsmessage: Denial of Service via
│                        │      │                   invalid DNS record parsing 
│                        │      ├ Description     : Parsing an invalid SVCB or HTTPS RR can panic when the size
│                        │      │                    of a parameter value overflows the message buffer. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-125
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ azure  : 2 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ╰ redhat : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-46600    
│                        │      │                  https://go.dev/cl/786345                                 
│                        │      │                  https://go.dev/issue/79795                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-46600          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5942                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-46600          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-07-21T20:17:01.213Z 
│                        │      ╰ LastModifiedDate: 2026-10-24T19:10:00.127Z 
│                        ├ [19] ╭ VulnerabilityID : CVE-2026-78661 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6860
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.62.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78661 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:949d613307b70eebf4771b7e61e849b7b89bbfaf4cefddfb3fe1
│                        │      │                   8ed78602a39c 
│                        │      ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Denial of
│                        │      │                   Service via crafted HTML input 
│                        │      ├ Description     : When coalescing adjacent text nodes in addText and
│                        │      │                   fosterParent, appending to an existing TextNode's Data via
│                        │      │                   string concatenation (n.Data += text) reallocated and
│                        │      │                   copied the accumulated string on every token. Inputs
│                        │      │                   containing many short text runs separated by ignored end
│                        │      │                   tags (such as "a</x>") caused O(n^2) allocations and byte
│                        │      │                   copies. Accumulate coalesced text in per-node byte slices
│                        │      │                   during parsing and materialize Data strings once at the end
│                        │      │                    of parse. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-407
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 2 
│                        │      │                  ╰ redhat: 3 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78661    
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78661           
│                        │      │                  https://go.dev/cl/849365                                 
│                        │      │                  https://go.dev/issue/82224                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78661          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6860                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78661          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-27T22:18:05.93Z 
│                        │      ╰ LastModifiedDate: 2026-11-04T17:17:37.673Z 
│                        ├ [20] ╭ VulnerabilityID : CVE-2026-78669 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6611
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78669 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:3c2b88bb116b7ffacc30ad273d933fffcc77b4ad2695cc0a3e3b
│                        │      │                   55d2c3d67fcb 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang.org/x/net/http2:
│                        │      │                   net/http: Denial of Service via excessive HTTP/2 SETTINGS
│                        │      │                   frames 
│                        │      ├ Description     : A malicious HTTP/2 peer can cause excessive CPU consumption
│                        │      │                    in the client or server by opening a large number of
│                        │      │                   streams and then sending many small SETTINGS frames
│                        │      │                   containing SETTINGS_INITIAL_WINDOW_SIZE values. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-405
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:88189              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98479              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78669         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78669                
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820           
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:89742              
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-88189.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98479                 
│                        │      │                  https://github.com/golang/go/issues/81742                     
│                        │      │                  https://go.dev/cl/847186                                      
│                        │      │                  https://go.dev/cl/847308                                      
│                        │      │                  https://go.dev/issue/81742                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78669.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98617.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78669               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6611                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78669               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:04.01Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.857Z 
│                        ├ [21] ╭ VulnerabilityID : CVE-2026-78659 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6603
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78659 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:aae144e493cee2c334facb9a62b9eadd076b950cf04eecb0f715
│                        │      │                   e68f3144fb3a 
│                        │      ├ Title           : net/http: golang.org/x/net/http2: golang: net/http: Denial
│                        │      │                   of Service via HTTP/2 trailer header memory exhaustion 
│                        │      ├ Description     : When "Trailer" headers are sent by a client, the HTTP
│                        │      │                   server internally uses the header values to populate the
│                        │      │                   Request.Trailer map passed to the server handler. Because
│                        │      │                   Request.Trailer is a map, each entry incurs memory
│                        │      │                   overhead. For HTTP/2 servers, a malicious client can
│                        │      │                   exploit this by sending a "Trailer" header that declares a
│                        │      │                   large number of fields, causing the server to allocate a
│                        │      │                   disproportionate amount of memory while bypassing
│                        │      │                   Server.MaxHeaderValueCount and Server.MaxHeaderBytes
│                        │      │                   limits. This exploit is not applicable for HTTP/1 servers,
│                        │      │                   which do not support multiplexing a large number of
│                        │      │                   requests over one TCP connection, and whose
│                        │      │                   Server.MaxHeaderBytes are calculated differently. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-405
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78659         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78659                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81857                     
│                        │      │                  https://go.dev/cl/847185                                      
│                        │      │                  https://go.dev/cl/847314                                      
│                        │      │                  https://go.dev/issue/81857                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78659.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-104779.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78659               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6603                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78659               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.27Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T16:35:35.9Z 
│                        ├ [22] ╭ VulnerabilityID : CVE-2026-78660 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6610
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78660 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:ec0ca8dfd641aba940b9b62a0f89f049dce241e0d29d54f3b95d
│                        │      │                   5b1ccb999b39 
│                        │      ├ Title           : net/http: golang: golang.org/x/net/http2: net/http: HTTP
│                        │      │                   response smuggling via malformed HTTP/2 framing headers 
│                        │      ├ Description     : Historically, we have been rather lax about malformed
│                        │      │                   framing-related headers in our HTTP/2 implementation, as
│                        │      │                   they cannot interfere with HTTP/2 framing. However, this
│                        │      │                   makes it possible for our HTTP/2 implementation to forward
│                        │      │                   responses containing such headers to an HTTP/1 client when
│                        │      │                   acting as a reverse proxy. If the HTTP/1 client also does
│                        │      │                   not behave strictly enough, this can result in response
│                        │      │                   smuggling. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-444
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :H/A:N 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :H/A:N 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78660         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78660                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81115                     
│                        │      │                  https://go.dev/cl/835145                                      
│                        │      │                  https://go.dev/cl/836385                                      
│                        │      │                  https://go.dev/issue/81115                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78660.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-103499.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78660               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6610                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78660               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.51Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.243Z 
│                        ├ [23] ╭ VulnerabilityID : CVE-2026-78663 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6612
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78663 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:1a26c7d2f6149fbef52b101a61888d339a7307aa3e5a19b14cae
│                        │      │                   466680467230 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang:
│                        │      │                   golang.org/x/net/http2: golang: flow control limit bypass
│                        │      │                   via double refund in HTTP/2 server 
│                        │      ├ Description     : The HTTP/2 server can refund connection-level flow control
│                        │      │                   twice for the same data: Once when a client resets a stream
│                        │      │                    (refunding data for any sent-but-unread portion of the
│                        │      │                   stream), and again when a request handler reads the
│                        │      │                   buffered data. A malicious client can exploit this to
│                        │      │                   bypass the configured connection-level flow control limit
│                        │      │                   (MaxReceiveBufferPerConnection). Total buffered data is
│                        │      │                   still limited by the concurrent stream limit and
│                        │      │                   stream-level flow control. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-675
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 2 
│                        │      │                  ├ azure  : 3 
│                        │      │                  ├ bitnami: 4 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :H/A:H 
│                        │      │                  │         ╰ V3Score : 9.1 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:L 
│                        │      │                            ╰ V3Score : 5.3 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78663         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78663                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81743                     
│                        │      │                  https://go.dev/cl/847187                                      
│                        │      │                  https://go.dev/cl/847310                                      
│                        │      │                  https://go.dev/issue/81743                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78663               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6612                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78663               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.647Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.42Z 
│                        ├ [24] ╭ VulnerabilityID : CVE-2026-97032 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6617
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.60.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97032 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:09163a4d1cd6bdf393a5949d1385e0ae0887d963521157330833
│                        │      │                   9e41f4c43ac7 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang:
│                        │      │                   golang.org/x/net/http2: net/http: Denial of Service via
│                        │      │                   concurrent HPACK encoder modification 
│                        │      ├ Description     : HTTP/2 servers could end up crashing due to inadvertently
│                        │      │                   modifying its HPACK encoder concurrently. This happens
│                        │      │                   because the server modifies the HPACK encoder from two
│                        │      │                   goroutines without synchronization: one uses the encoder to
│                        │      │                    encode a HEADERS frame as part of a response sent to a
│                        │      │                   client and the other modifies the encoder's table size when
│                        │      │                    handling a SETTINGS frame containing
│                        │      │                   SETTINGS_HEADER_TABLE_SIZE that a client sends. A malicious
│                        │      │                    client can repeatedly send a request while changing the
│                        │      │                   header table size to crash the server. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-362
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 3 
│                        │      │                  ├ azure  : 3 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 5.9 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-97032         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-97032                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81867                     
│                        │      │                  https://go.dev/cl/847188                                      
│                        │      │                  https://go.dev/cl/847313                                      
│                        │      │                  https://go.dev/issue/81867                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97032               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6617                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-97032               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:06.213Z 
│                        │      ╰ LastModifiedDate: 2026-10-15T16:18:24.967Z 
│                        ├ [25] ╭ VulnerabilityID : CVE-2026-97045 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6866
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/net@v0.55.0 
│                        │      ├ PkgName         : golang.org/x/net 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/net@v0.55.0 
│                        │      │                  ╰ UID : 2f843a7f8b510757 
│                        │      ├ InstalledVersion: v0.55.0 
│                        │      ├ FixedVersion    : 0.62.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97045 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:7bb17591303749711c55f61e27546046d9afe1427bada67bf886
│                        │      │                   d0a0424b3aca 
│                        │      ├ Title           : golang.org/x/net/html: golang.org/x/net/html: Cross-Site
│                        │      │                   Scripting via improper namespace handling during HTML
│                        │      │                   rendering 
│                        │      ├ Description     : In childTextNodesAreLiteral, walking up the tree previously
│                        │      │                    stopped at the nearest foreign ancestor once an HTML
│                        │      │                   integration point was found. However, that integration
│                        │      │                   point may itself be a descendant of an element that was
│                        │      │                   foster-parented into a foreign namespace (such as <mglyph>
│                        │      │                   or <malignmark> fostered under <mtext>), causing a parser
│                        │      │                   to resolve the subtree in a different foreign namespace
│                        │      │                   upon re-parsing the rendered output. Continue walking the
│                        │      │                   full ancestor chain and verify that every transition from a
│                        │      │                    non-empty namespace occurs at an HTML integration point
│                        │      │                   before emitting literal text. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                 
│                        │      │                  ──────
│                        │      │                  CWE-79
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ amazon: 3 
│                        │      │                  ├ azure : 2 
│                        │      │                  ╰ redhat: 2 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:
│                        │      │                           │           L/A:N 
│                        │      │                           ╰ V3Score : 6.1 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-97045    
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-97045           
│                        │      │                  https://go.dev/cl/855121                                 
│                        │      │                  https://go.dev/issue/82622                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/sqrs2vTx_Xs
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97045          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6866                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-97045          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-27T22:19:22.613Z 
│                        │      ╰ LastModifiedDate: 2026-11-04T17:17:38.33Z 
│                        ├ [26] ╭ VulnerabilityID : CVE-2026-56851 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6629
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/text@v0.37.0 
│                        │      ├ PkgName         : golang.org/x/text 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/text@v0.37.0 
│                        │      │                  ╰ UID : 8481703a747ddd9e 
│                        │      ├ InstalledVersion: v0.37.0 
│                        │      ├ FixedVersion    : 0.41.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56851 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:d61217bacaf3d894c8657102f20341229383abebdcc1acba4da4
│                        │      │                   2a832bd96821 
│                        │      ├ Title           : golang.org/x/text: golang.org/x/text: Denial of Service via
│                        │      │                    out-of-bounds slice error in Nickname profile 
│                        │      ├ Description     : The Nickname profile can panic with an out-of-bounds slice
│                        │      │                   error when transforming crafted input into a short
│                        │      │                   destination buffer. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-787
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ azure : 3 
│                        │      │                  ├ redhat: 3 
│                        │      │                  ╰ ubuntu: 2 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                            
│                        │      │                  ─────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56851
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-56851       
│                        │      │                  https://github.com/golang/go/issues/80112            
│                        │      │                  https://go.dev/cl/793360                             
│                        │      │                  https://go.dev/issue/80112                           
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56851      
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6629                 
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56851      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-07T18:17:20.903Z 
│                        │      ╰ LastModifiedDate: 2026-10-08T21:35:53.89Z 
│                        ├ [27] ╭ VulnerabilityID : CVE-2026-56852 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5970
│                        │      │                  
│                        │      ├ PkgID           : golang.org/x/text@v0.37.0 
│                        │      ├ PkgName         : golang.org/x/text 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/golang.org/x/text@v0.37.0 
│                        │      │                  ╰ UID : 8481703a747ddd9e 
│                        │      ├ InstalledVersion: v0.37.0 
│                        │      ├ FixedVersion    : 0.39.0 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56852 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:0520056b72b81b8f7b3039478d09dc628cb0646d5f19dec7093f
│                        │      │                   b3355c60c54f 
│                        │      ├ Title           : golang.org/x/text: golang.org/x/text: Denial of Service via
│                        │      │                    invalid UTF-8 input 
│                        │      ├ Description     : A norm.Iter can enter an infinite loop when handling input
│                        │      │                   containing invalid UTF-8 bytes. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-835
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                                    
│                        │      │                  ─────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:70201             
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56852        
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-56852               
│                        │      │                  https://bugzilla.redhat.com/2456335                          
│                        │      │                  https://bugzilla.redhat.com/2467809                          
│                        │      │                  https://bugzilla.redhat.com/2504233                          
│                        │      │                  https://bugzilla.redhat.com/2508234                          
│                        │      │                  https://bugzilla.redhat.com/2515815                          
│                        │      │                  https://bugzilla.redhat.com/2515820                          
│                        │      │                  https://bugzilla.redhat.com/2515827                          
│                        │      │                  https://bugzilla.redhat.com/2515838                          
│                        │      │                  https://bugzilla.redhat.com/2515839                          
│                        │      │                  https://bugzilla.redhat.com/2515840                          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2456335          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467809          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2504233          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2508234          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515840          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2518147          
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-17106
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-19730
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33810
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-42499
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56852
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56859
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862
│                        │      │                  https://errata.almalinux.org/10/ALSA-2026-70201.html         
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:70201                
│                        │      │                  https://github.com/golang/go/issues/80142                    
│                        │      │                  https://go.dev/cl/794100                                     
│                        │      │                  https://go.dev/issue/80142                                   
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-56852.html             
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-70201.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56852              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5970                         
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56852              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-07-21T20:17:02.867Z 
│                        │      ╰ LastModifiedDate: 2026-10-24T19:10:00.127Z 
│                        ├ [28] ╭ VulnerabilityID : CVE-2026-84304 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-vp52-pcj8-j9qc
│                        │      │                  
│                        │      ├ PkgID           : google.golang.org/grpc@v1.81.1 
│                        │      ├ PkgName         : google.golang.org/grpc 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/google.golang.org/grpc@v1.81.1 
│                        │      │                  ╰ UID : 53f12763215d3977 
│                        │      ├ InstalledVersion: v1.81.1 
│                        │      ├ FixedVersion    : 1.83.1 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84304 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:a513e70ecd6c9d032ad40117bddc694ab522c22de43c5583b1f2
│                        │      │                   62ee5a54d8d4 
│                        │      ├ Title           : google.golang.org/grpc: gRPC-Go: Denial of Service via
│                        │      │                   HTTP/2 DATA Frame Fragmentation 
│                        │      ├ Description     : gRPC-Go is the Go language implementation of gRPC. Prior to
│                        │      │                    1.83.1, internal/transport/transport.go stores each
│                        │      │                   fragmented HTTP/2 DATA frame as a separate recvMsg in
│                        │      │                   recvBuffer, so millions of one-byte frames can consume
│                        │      │                   disproportionate heap memory even when payload bytes remain
│                        │      │                    within connection and stream flow-control windows. An
│                        │      │                   unauthenticated remote attacker can use concurrent
│                        │      │                   multiplexed streams to exhaust process memory and cause a
│                        │      │                   runtime panic or out-of-memory termination. Receive-buffer
│                        │      │                   compaction is enabled by default and can be controlled
│                        │      │                   temporarily with
│                        │      │                   GRPC_GO_EXPERIMENTAL_ENABLE_RECEIVE_BUFFER_COMPACTION. This
│                        │      │                    issue is fixed in version 1.83.1. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-400
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ azure : 3 
│                        │      │                  ├ ghsa  : 3 
│                        │      │                  ├ redhat: 3 
│                        │      │                  ╰ ubuntu: 2 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N
│                        │      │                  │        │            /VI:N/VA:H/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 8.7 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-84304       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-84304              
│                        │      │                  https://github.com/grpc/grpc-go                             
│                        │      │                  https://github.com/grpc/grpc-go/commit/7354d9c8debb4bcf2225b
│                        │      │                  f429857078de310c176                                         
│                        │      │                  https://github.com/grpc/grpc-go/commit/8cfeca0e1ee5ea0980dcc
│                        │      │                  320e20240fa1079ec77                                         
│                        │      │                  https://github.com/grpc/grpc-go/pull/9331                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/pull/9333                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/pull/9333%20%28v1.83.x%20bac
│                        │      │                  kport%29                                                    
│                        │      │                  https://github.com/grpc/grpc-go/releases/tag/v1.83.1        
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/security/advisories/GHSA-vp5
│                        │      │                  2-pcj8-j9qc                                                 
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84304             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84304             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-01T19:17:30.743Z 
│                        │      ╰ LastModifiedDate: 2026-09-09T21:09:13.08Z 
│                        ├ [29] ╭ VulnerabilityID : CVE-2026-84445 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-2v4p-qf9q-27wj
│                        │      │                  
│                        │      ├ PkgID           : google.golang.org/grpc@v1.81.1 
│                        │      ├ PkgName         : google.golang.org/grpc 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/google.golang.org/grpc@v1.81.1 
│                        │      │                  ╰ UID : 53f12763215d3977 
│                        │      ├ InstalledVersion: v1.81.1 
│                        │      ├ FixedVersion    : 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3,
│                        │      │                   1.85.0-dev.0.20260825072537-93e31b48545e 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84445 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:2ca32d0dba9bf34b3f658ca6e16d0e1654a9488aa89fc290a282
│                        │      │                   bfdcb100e375 
│                        │      ├ Title           : google.golang.org/grpc: gRPC-Go: Denial of Service via
│                        │      │                   malformed RPC requests 
│                        │      ├ Description     : gRPC-Go is the Go language implementation of gRPC. Prior to
│                        │      │                    1.82.2 and 1.83.2, servers created with
│                        │      │                   xds.NewGRPCServer() allow
│                        │      │                   internal/transport/http2_server.go to accept an RPC
│                        │      │                   containing neither the :authority header nor the Host
│                        │      │                   header, while RouteAndProcess in
│                        │      │                   internal/xds/server/routing.go assumes that an authority
│                        │      │                   value exists and indexes the empty slice. A remote client
│                        │      │                   that can complete transport connection establishment can
│                        │      │                   trigger an index-out-of-bounds panic that is not recovered
│                        │      │                   by the per-RPC goroutine and terminates the entire server
│                        │      │                   process. In insecure or ordinary TLS deployments the
│                        │      │                   request can be unauthenticated, while strict mTLS or ALTS
│                        │      │                   deployments require valid transport credentials before the
│                        │      │                   malformed RPC can reach the interceptor. This issue is
│                        │      │                   fixed in versions 1.82.2 and 1.83.2. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-129
│                        │      │                  CWE-248
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma  : 3 
│                        │      │                  ├ azure : 3 
│                        │      │                  ├ ghsa  : 3 
│                        │      │                  ├ redhat: 3 
│                        │      │                  ╰ rocky : 3 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N
│                        │      │                  │        │            /VI:N/VA:H/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 8.7 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:
│                        │      │                           │           N/A:H 
│                        │      │                           ╰ V3Score : 7.5 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:76743            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:95272            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-84445       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-84445              
│                        │      │                  https://bugzilla.redhat.com/2533175                         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2533175         
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-8444
│                        │      │                  5                                                           
│                        │      │                  https://errata.almalinux.org/10/ALSA-2026-76743.html        
│                        │      │                                                                              
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:95272               
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go                             
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/commit/3822494d8ea03b992c089
│                        │      │                  fd2a195f041762fffb7                                         
│                        │      │                  https://github.com/grpc/grpc-go/commit/8668b69c167df908b6b36
│                        │      │                  66dcbf40992b9e932a4                                         
│                        │      │                  https://github.com/grpc/grpc-go/commit/93e31b48545e2a8aaeb6e
│                        │      │                  06b47fb249f94e6297f                                         
│                        │      │                  https://github.com/grpc/grpc-go/issues/9354                 
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/pull/9365                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/pull/9366                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/pull/9367                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/releases/tag/v1.82.2        
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/releases/tag/v1.83.2        
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/security/advisories/GHSA-2v4
│                        │      │                  p-qf9q-27wj                                                 
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84445             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84445             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-14T17:17:51.743Z 
│                        │      ╰ LastModifiedDate: 2026-09-25T14:10:13.927Z 
│                        ├ [30] ╭ VulnerabilityID : GHSA-hrxh-6v49-42gf 
│                        │      ├ PkgID           : google.golang.org/grpc@v1.81.1 
│                        │      ├ PkgName         : google.golang.org/grpc 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/google.golang.org/grpc@v1.81.1 
│                        │      │                  ╰ UID : 53f12763215d3977 
│                        │      ├ InstalledVersion: v1.81.1 
│                        │      ├ FixedVersion    : 1.82.1 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://github.com/advisories/GHSA-hrxh-6v49-42gf 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:d87873c3aae53bef02a58755b03c4c4834bb08ff4a550405efe9
│                        │      │                   ba661e035640 
│                        │      ├ Title           : gRPC-Go: xDS RBAC and HTTP/2 Vulnerabilities 
│                        │      ├ Description     : Multiple security vulnerabilities have been identified and
│                        │      │                   addressed in grpc-go affecting the xDS RBAC authorization
│                        │      │                   engine (internal/xds/rbac) and the HTTP/2 transport server
│                        │      │                   implementation (internal/transport). These vulnerabilities
│                        │      │                   could result in:
│                        │      │                   
│                        │      │                   - Authorization Bypass (Fail-Open) when translating xDS
│                        │      │                   RBAC policies containing `Metadata` or
│                        │      │                   `RequestedServerName` fields.
│                        │      │                   - Denial of Service (High CPU Consumption) due to an HTTP/2
│                        │      │                    Rapid Reset mitigation bypass during client-initiated
│                        │      │                   stream resets.
│                        │      │                   - Denial of Service (Server Panic) when parsing crafted xDS
│                        │      │                    RBAC policies containing `NOT` rules around unsupported
│                        │      │                   fields.
│                        │      │                   ### Impact
│                        │      │                   _What kind of vulnerability is it? Who is impacted?_
│                        │      │                   #### xDS RBAC Authorization Bypass via `Metadata` &
│                        │      │                   `RequestedServerName` matchers
│                        │      │                   - Affected Component: xDS RBAC 
│                        │      │                   - Impact: When building policy matchers for gRPC RBAC from
│                        │      │                   xDS configurations, unsupported `permission` and
│                        │      │                   `principal` rules (specifically `Metadata` and
│                        │      │                   `RequestedServerName`) were silently ignored and treated as
│                        │      │                    no-ops.
│                        │      │                     - If an authorization policy relied purely on these
│                        │      │                   matchers for access control, treating those rules as no-ops
│                        │      │                    effectively removed the restrictions.
│                        │      │                   - If these unsupported rules were nested inside logical
│                        │      │                   `NOT` rules (`Permission_NotRule` / `Principal_NotId`) or
│                        │      │                   multi-condition `OR/AND` rules, silently dropping them
│                        │      │                   changed the boolean logic flow of the authorization
│                        │      │                   engine.
│                        │      │                   As a result, policy evaluation decisions could fail open,
│                        │      │                   allowing unauthorized clients to access protected gRPC
│                        │      │                   services or resources.
│                        │      │                   #### HTTP/2 Rapid Reset Mitigation Bypass / Denial of
│                        │      │                   Service via Stream Aborts
│                        │      │                   - Affected Component: HTTP/2 transport
│                        │      │                   - Impact: Earlier mitigations in grpc-go for HTTP/2 Rapid
│                        │      │                   Reset only applied threshold checks to items that directly
│                        │      │                   resulted in control frames being written back to the wire,
│                        │      │                   such as `SETTINGS` ACKs or server-initiated `RST_STREAM`s.
│                        │      │                   When a client initiated a rapid flood of stream creation
│                        │      │                   (`HEADERS`) immediately followed by stream termination
│                        │      │                   `RST_STREAM`, items queued up in the control buffer without
│                        │      │                    counting against the transport response frame threshold.
│                        │      │                   An attacker can repeatedly trigger this flood sequence to
│                        │      │                   bypass reader blocking, resulting in high CPU usage, and
│                        │      │                   Denial of Service (DoS).
│                        │      │                   #### Denial of Service (Panic) in xDS RBAC Engine via
│                        │      │                   Unsupported Fields inside NOT Rules
│                        │      │                   - Impact: The xDS RBAC policy translators recursively
│                        │      │                   generate matchers for nested rules. When a `NOT` rule
│                        │      │                   wrapped an unsupported or unhandled field (such as
│                        │      │                   `SourcedMetadata`), the recursive step returned an empty
│                        │      │                   matcher. This could result in a runtime panic when the RBAC
│                        │      │                    engine attempts to authorize an incoming request.
│                        │      │                   An attacker or misconfigured/malicious xDS management
│                        │      │                   server delivering an LDS/RDS update containing a `NOT` rule
│                        │      │                    around an unhandled field causes the gRPC server process
│                        │      │                   to crash immediately (CWE-248 / Denial of Service).
│                        │      │                   ### Patches
│                        │      │                   _Has the problem been patched? What versions should users
│                        │      │                   upgrade to?_
│                        │      │                   All three issues have been fixed in `master` and will be
│                        │      │                   released in 1.82.1 shortly.
│                        │      │                   ### Workarounds
│                        │      │                   _Is there a way for users to fix or remediate the
│                        │      │                   vulnerability without upgrading?_
│                        │      │                   If upgrading grpc-go immediately is not possible, apply the
│                        │      │                    following workarounds based on your deployment
│                        │      │                   architecture:
│                        │      │                   * For xDS RBAC Vulnerabilities & Panics: Ensure that
│                        │      │                   upstream xDS management servers do not push RBAC policies
│                        │      │                   containing `Metadata`, `RequestedServerName`, or `NOT`
│                        │      │                   rules wrapping unsupported fields (such as
│                        │      │                   `SourcedMetadata`) to grpc-go servers.
│                        │      │                   * For HTTP/2 Rapid Reset DOS: Configure upstream reverse
│                        │      │                   proxies or load balancers (such as Envoy) with strict
│                        │      │                   HTTP/2 `max_concurrent_streams` limits and active rate
│                        │      │                   limiting on `RST_STREAM` frequency per connection.
│                        │      │                   ### Severity
│                        │      │                     | Vulnerability | Qualitative Severity | Approximate CVSS
│                        │      │                    v3.1 Score | Primary Impact |
│                        │      │                     | :--- | :--- | :--- | :--- |
│                        │      │                     | **xDS RBAC Authorization Bypass** | **High** | `8.2` |
│                        │      │                   Unauthorized Access / Fail-Open |
│                        │      │                     | **HTTP/2 Rapid Reset DOS Bypass** | **High** | `7.5` |
│                        │      │                   High CPU Consumption / Denial of Service |
│                        │      │                     | **xDS RBAC Engine Server Panic** | **Medium** | `5.9` |
│                        │      │                    Process Crash / Denial of Service | 
│                        │      ├ Severity        : HIGH 
│                        │      ├ VendorSeverity   ─ ghsa: 3 
│                        │      ├ CVSS             ─ ghsa ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/V
│                        │      │                         │            I:H/VA:H/SC:N/SI:N/SA:N 
│                        │      │                         ╰ V40Score : 8.8 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://advisory.echohq.com/cve/GHSA-hrxh-6v49-42gf         
│                        │      │                  https://github.com/advisories/GHSA-hrxh-6v49-42gf           
│                        │      │                  https://github.com/grpc/grpc-go                             
│                        │      │                  https://github.com/grpc/grpc-go/commit/4ea465d4ab98013f72a14
│                        │      │                  2fe0fc89c19770b2935                                         
│                        │      │                  https://github.com/grpc/grpc-go/pull/9236                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/releases/tag/v1.82.1        
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/security/advisories/GHSA-hrx
│                        │      │                  h-6v49-42gf                                                 
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-07-21T22:03:55Z 
│                        │      ╰ LastModifiedDate: 2026-07-21T22:03:56Z 
│                        ├ [31] ╭ VulnerabilityID : CVE-2026-84303 
│                        │      ├ VendorIDs                           
│                        │      │                  ───────────────────
│                        │      │                  GHSA-qc2q-p7wx-3px3
│                        │      │                  
│                        │      ├ PkgID           : google.golang.org/grpc@v1.81.1 
│                        │      ├ PkgName         : google.golang.org/grpc 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/google.golang.org/grpc@v1.81.1 
│                        │      │                  ╰ UID : 53f12763215d3977 
│                        │      ├ InstalledVersion: v1.81.1 
│                        │      ├ FixedVersion    : 1.83.1 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ SeveritySource  : ghsa 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-84303 
│                        │      ├ DataSource       ╭ ID  : ghsa 
│                        │      │                  ├ Name: GitHub Security Advisory Go 
│                        │      │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+
│                        │      │                          ecosystem%3Ago 
│                        │      ├ Fingerprint     : sha256:a5de63a20a71dde87b9c809568d3bb3cdb79d65bbaebfbf9725c
│                        │      │                   5b071578deac 
│                        │      ├ Title           : github.com/grpc/grpc-go: gRPC-Go: RBAC policy bypass and
│                        │      │                   validation evasion via mixed-case header matching 
│                        │      ├ Description     : gRPC-Go is the Go language implementation of gRPC. Prior to
│                        │      │                    1.83.1, the xDS RBAC HTTP filter in
│                        │      │                   internal/xds/httpfilter/rbac/rbac.go does not lowercase
│                        │      │                   header matcher names in normalizeHeaderMatcher even though
│                        │      │                   incoming metadata keys are lowercase. A DENY policy using a
│                        │      │                    mixed-case name such as X-Role or User-Agent therefore
│                        │      │                   does not match and fails open, allowing requests that
│                        │      │                   should be rejected. The same case mismatch permits :Scheme
│                        │      │                   or Grpc-Status to evade gRFC A41 validation and prevents
│                        │      │                   Host from being rewritten to :authority. This issue is
│                        │      │                   fixed in version 1.83.1. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-178
│                        │      │                  CWE-863
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ ghsa  : 2 
│                        │      │                  ├ redhat: 2 
│                        │      │                  ╰ ubuntu: 2 
│                        │      ├ CVSS             ╭ ghsa   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:L
│                        │      │                  │        │            /VI:L/VA:N/SC:N/SI:N/SA:N 
│                        │      │                  │        ╰ V40Score : 6.3 
│                        │      │                  ╰ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:
│                        │      │                           │           L/A:N 
│                        │      │                           ╰ V3Score : 6.5 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-84303       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-84303              
│                        │      │                  https://github.com/grpc/grpc-go                             
│                        │      │                  https://github.com/grpc/grpc-go/commit/db9482836c298f234c896
│                        │      │                  cf82ab68cafc78237f8                                         
│                        │      │                  https://github.com/grpc/grpc-go/commit/ebba6f3f1b206e2b4dc4d
│                        │      │                  1d5a96d18430302c2fe                                         
│                        │      │                  https://github.com/grpc/grpc-go/pull/9332                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/pull/9335                   
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/pull/9335%20%28v1.83.x%20bac
│                        │      │                  kport%29                                                    
│                        │      │                  https://github.com/grpc/grpc-go/releases/tag/v1.83.1        
│                        │      │                                                                              
│                        │      │                  https://github.com/grpc/grpc-go/security/advisories/GHSA-qc2
│                        │      │                  q-p7wx-3px3                                                 
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-84303             
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-84303             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-09-01T19:17:30.6Z 
│                        │      ╰ LastModifiedDate: 2026-09-09T21:09:13.08Z 
│                        ├ [32] ╭ VulnerabilityID : CVE-2026-111943 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6809
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.10, 1.27.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-111943 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:2a661154511494b3f7f213f439741d8a20fc1d9aa12bcefc6a07
│                        │      │                   508e81848c02 
│                        │      ├ Title           : crypto/x509: golang: crypto/x509: Man-in-the-middle attacks
│                        │      │                    via untrusted intermediate certificates 
│                        │      ├ Description     : On most platforms, Go uses the given system root
│                        │      │                   certificates. However, in some narrower cases, the system
│                        │      │                   trust stores may not be updated without further action. To
│                        │      │                   defend against the narrower set of cases that may remain
│                        │      │                   affected, a denylist was added in crypto/x509 to return an
│                        │      │                   error when calling Verify with any of the known
│                        │      │                   intermediate certificates that are no longer considered to
│                        │      │                   be trustworthy. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-299
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 2 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 2 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I
│                        │      │                  │         │           :H/A:N 
│                        │      │                  │         ╰ V3Score : 6.8 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I
│                        │      │                            │           :H/A:N 
│                        │      │                            ╰ V3Score : 6.8 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  http://www.openwall.com/lists/oss-security/2026/10/20/29      
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:95638              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98539              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-111943        
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-95638.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98539                 
│                        │      │                  https://github.com/golang/go/issues/82345                     
│                        │      │                  https://go.dev/cl/851047                                      
│                        │      │                  https://go.dev/issue/82345                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/66pojueaQek     
│                        │      │                  https://groups.google.com/g/golang-nuts/c/K22sG2AYnKU         
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-111943.html             
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98610.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-111943              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6809                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-111943              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-21T01:17:20.797Z 
│                        │      ╰ LastModifiedDate: 2026-10-30T13:18:28.74Z 
│                        ├ [33] ╭ VulnerabilityID : CVE-2026-27145 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5037
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.11, 1.26.4 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-27145 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:ef9b03c3743af9f955b46bc24970a4d0a23e72cfe7d4ca5a9c9e
│                        │      │                   61022b876299 
│                        │      ├ Title           : crypto/x509: golang: golang crypto/x509: Denial of Service
│                        │      │                   via excessive processing of DNS SAN entries 
│                        │      ├ Description     : (*x509.Certificate).VerifyHostname previously called
│                        │      │                   matchHostnames in a loop over all DNS Subject Alternative
│                        │      │                   Name (SAN) entries. This caused strings.Split(host, ".") to
│                        │      │                    execute repeatedly on the same input hostname. With a
│                        │      │                   large DNS SAN list, verification costs scaled quadratically
│                        │      │                    based on the number of SAN entries multiplied by the
│                        │      │                   hostname's label count. Because x509.Verify validates
│                        │      │                   hostnames before building the certificate chain, this
│                        │      │                   overhead occurred even for untrusted certificates. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-606
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 2 
│                        │      │                  ├ azure      : 2 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:23262            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:23264            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:29980            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:29981            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33574            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34357            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34359            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35832            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36317            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36648            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36797            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:38995            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39005            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39573            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39879            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41030            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41036            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41930            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42043            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42047            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42049            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42050            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42051            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42079            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42080            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42082            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42142            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42150            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42151            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42240            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42644            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42946            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:44622            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:46394            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:46395            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47149            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47735            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47737            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49702            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49703            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49705            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49712            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49729            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49744            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49765            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49770            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:50205            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:50319            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51057            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51187            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:52946            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53374            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53412            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53413            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53415            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53416            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53530            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54168            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54401            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54427            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54432            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54435            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54441            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54500            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54525            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54531            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54603            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54757            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:55899            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57194            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57482            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57488            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57649            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59556            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59557            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59558            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59559            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59579            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59593            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60025            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60315            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60354            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60386            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60387            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60388            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60390            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60391            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:61253            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:61314            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:63016            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66022            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:68334            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:68335            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:97644            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-27145       
│                        │      │                  https://bugzilla.redhat.com/2480756                         
│                        │      │                  https://bugzilla.redhat.com/2484207                         
│                        │      │                  https://bugzilla.redhat.com/2498152                         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467822         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2484207         
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-2714
│                        │      │                  5                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3381
│                        │      │                  1                                                           
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-38995.html         
│                        │      │                                                                              
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:97644               
│                        │      │                                                                              
│                        │      │                  https://go.dev/cl/783621                                    
│                        │      │                                                                              
│                        │      │                  https://go.dev/issue/79694                                  
│                        │      │                                                                              
│                        │      │                  https://groups.google.com/g/golang-announce/c/tKs3rmcBcKw   
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-27145.html            
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98617.html        
│                        │      │                                                                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-27145             
│                        │      │                                                                              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5037                        
│                        │      │                                                                              
│                        │      │                  https://security.access.redhat.com/data/csaf/v2/vex/2026/cve
│                        │      │                  -2026-27145.json                                            
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-27145             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-06-02T23:16:35.57Z 
│                        │      ╰ LastModifiedDate: 2026-09-18T13:17:43.283Z 
│                        ├ [34] ╭ VulnerabilityID : CVE-2026-33818 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5972
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.13, 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-33818 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:ff8360b8bc096a3a4b1b5c3f23a9e05b788f1dcc0ec297e095a1
│                        │      │                   53ac6e36c63c 
│                        │      ├ Title           : encoding/asn1: golang: Go encoding/asn1: Denial of Service
│                        │      │                   via excessive recursion in Unmarshal 
│                        │      ├ Description     : Enforce a recursion limit in Unmarshal to prevent stack
│                        │      │                   exhaustion when parsing deeply-nested, recursive
│                        │      │                   structures. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-400
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67161              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98502              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-33818         
│                        │      │                  https://bugzilla.redhat.com/2515815                           
│                        │      │                  https://bugzilla.redhat.com/2515820                           
│                        │      │                  https://bugzilla.redhat.com/2515839                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-67161.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98502                 
│                        │      │                  https://github.com/golang/go/issues/80405                     
│                        │      │                  https://go.dev/cl/814980                                      
│                        │      │                  https://go.dev/issue/80405                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-33818.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98617.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-33818               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5972                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-33818               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:19.84Z 
│                        │      ╰ LastModifiedDate: 2026-09-03T16:37:52.17Z 
│                        ├ [35] ╭ VulnerabilityID : CVE-2026-39821 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5026
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.13, 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-39821 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:f3ceae4ad2a3e77a77fd280a4ba3bccd3c894bbee3dd68488113
│                        │      │                   cc246ec82a3b 
│                        │      ├ Title           : golang.org/x/net/idna: golang: net/http:
│                        │      │                   golang.org/x/net/idna: Privilege escalation via incorrect
│                        │      │                   Punycode label processing 
│                        │      ├ Description     : The ToASCII and ToUnicode functions incorrectly accept
│                        │      │                   Punycode-encoded labels that decode to an ASCII-only label.
│                        │      │                    For example, ToUnicode("xn--example-.com") incorrectly
│                        │      │                   returns the name "example.com" rather than an error. This
│                        │      │                   behavior can lead to privilege escalation in programs using
│                        │      │                    the idna package. For example, a program which performs
│                        │      │                   privilege checks on the ASCII hostname may reject
│                        │      │                   "example.com" but permit "xn--example-.com". If that
│                        │      │                   program subsequently converts the ASCII hostname to
│                        │      │                   Unicode, it will inadvertently permits access to the
│                        │      │                   Unicode name "example.com". 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                   
│                        │      │                  ────────
│                        │      │                  CWE-1289
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 4 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 3 
│                        │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:C/C:H/I:
│                        │      │                           │           H/A:N 
│                        │      │                           ╰ V3Score : 8.2 
│                        │      ├ References                                                                   
│                        │      │                  ────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:23262            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:23264            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:26546            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:26547            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30650            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30651            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30853            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30854            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:30855            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33155            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33160            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33163            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33173            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33183            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33524            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:33531            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34342            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34357            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34359            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34364            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:34789            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35826            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35827            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35828            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35829            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35830            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35831            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35993            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:35994            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36105            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36167            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36207            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36648            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36651            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36796            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36797            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36808            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36820            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:36883            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:37387            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:37435            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:37436            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:38995            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39005            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39573            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:39879            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:40118            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:40262            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:40945            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41019            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41030            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41031            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41036            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41055            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41066            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41928            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:41930            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42043            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42047            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42048            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42049            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42050            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42051            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42078            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42079            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42080            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42082            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42132            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42142            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42146            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42150            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42151            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42240            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42644            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42796            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:42852            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:43038            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:43052            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:43692            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:44622            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:44624            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:46395            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47149            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47735            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47737            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:47952            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49702            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:49712            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:50300            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:50843            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51033            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51112            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51187            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51194            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:51341            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:52826            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53374            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53412            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53413            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53415            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:53530            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54191            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54274            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54283            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54284            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54285            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54286            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54287            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54395            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54401            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54435            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54441            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54531            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54580            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:54757            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56143            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56223            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56340            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:56431            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57194            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57541            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57649            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:57845            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59546            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59549            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:59562            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60315            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60354            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60387            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:60520            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:61245            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:61253            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:62549            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:63134            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65126            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65153            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65359            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65534            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65851            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65886            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66016            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66022            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66350            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66432            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67149            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67159            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67160            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67287            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67319            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67517            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:68504            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-39821       
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-39821              
│                        │      │                  https://bugzilla.redhat.com/2315719                         
│                        │      │                  https://bugzilla.redhat.com/2341751                         
│                        │      │                  https://bugzilla.redhat.com/2467820                         
│                        │      │                  https://bugzilla.redhat.com/2480756                         
│                        │      │                  https://bugzilla.redhat.com/2515815                         
│                        │      │                  https://bugzilla.redhat.com/2515820                         
│                        │      │                  https://bugzilla.redhat.com/2515827                         
│                        │      │                  https://bugzilla.redhat.com/2515838                         
│                        │      │                  https://bugzilla.redhat.com/2515839                         
│                        │      │                  https://bugzilla.redhat.com/2515840                         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2456333         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2456339         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467809         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467820         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467822         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2480756         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2484204         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839         
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515840         
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3228
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3228
│                        │      │                  1                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3381
│                        │      │                  1                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3381
│                        │      │                  8                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3982
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-3982
│                        │      │                  1                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-4249
│                        │      │                  9                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-4250
│                        │      │                  4                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  3                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  8                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5685
│                        │      │                  9                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5686
│                        │      │                  0                                                           
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-5686
│                        │      │                  2                                                           
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-66016.html         
│                        │      │                                                                              
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:65886               
│                        │      │                                                                              
│                        │      │                  https://go.dev/cl/767220                                    
│                        │      │                                                                              
│                        │      │                  https://go.dev/cl/796421                                    
│                        │      │                                                                              
│                        │      │                  https://go.dev/issue/78760                                  
│                        │      │                                                                              
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI   
│                        │      │                                                                              
│                        │      │                  https://groups.google.com/g/golang-announce/c/iI-mYSI0lu8   
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-39821.html            
│                        │      │                                                                              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-97386.html        
│                        │      │                                                                              
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-39821             
│                        │      │                                                                              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5026                        
│                        │      │                                                                              
│                        │      │                  https://security.access.redhat.com/data/csaf/v2/vex/2026/cve
│                        │      │                  -2026-39821.json                                            
│                        │      │                  https://ubuntu.com/security/notices/USN-8416-1              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8883-1              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8883-2              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8900-1              
│                        │      │                                                                              
│                        │      │                  https://ubuntu.com/security/notices/USN-8914-1              
│                        │      │                                                                              
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-39821             
│                        │      │                                                                              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-05-22T16:16:20.41Z 
│                        │      ╰ LastModifiedDate: 2026-11-23T21:17:03.49Z 
│                        ├ [36] ╭ VulnerabilityID : CVE-2026-39822 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-4970
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.12, 1.26.5, 1.27.0-rc.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-39822 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:0e30dbe9275eec2ecc571acc5efb504f2140780c75b6ecb62751
│                        │      │                   b2dfefb986de 
│                        │      ├ Title           : golang: Go os.Root: Symlink following vulnerability allows
│                        │      │                   directory traversal 
│                        │      ├ Description     : On Unix systems, opening a file in an os.Root improperly
│                        │      │                   follows symlinks to locations outside of the Root when the
│                        │      │                   final path component of the a path is a symbolic link and
│                        │      │                   the path ends in /. For example, 'root.Open("symlink/")'
│                        │      │                   will open "symlink" even when "symlink" is a symbolic link
│                        │      │                   pointing outside of the root. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                 
│                        │      │                  ──────
│                        │      │                  CWE-61
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 2 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I
│                        │      │                  │         │           :H/A:H 
│                        │      │                  │         ╰ V3Score : 7.8 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I
│                        │      │                            │           :H/A:H 
│                        │      │                            ╰ V3Score : 7.8 
│                        │      ├ References                                                                    
│                        │      │                  ─────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:38878             
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:38995             
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-39822        
│                        │      │                  https://bugzilla.redhat.com/2480756                          
│                        │      │                  https://bugzilla.redhat.com/2484207                          
│                        │      │                  https://bugzilla.redhat.com/2498152                          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2498152          
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-39822
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-38995.html          
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:38878                
│                        │      │                  https://github.com/golang/go/issues/79005                    
│                        │      │                  https://go.dev/cl/797880                                     
│                        │      │                  https://go.dev/issue/79005                                   
│                        │      │                  https://groups.google.com/g/golang-announce/c/OrmQE_Yp5Sc    
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-39822.html             
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-38995.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-39822              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-4970                         
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-39822              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-07-08T17:17:21.31Z 
│                        │      ╰ LastModifiedDate: 2026-10-25T17:10:00.197Z 
│                        ├ [37] ╭ VulnerabilityID : CVE-2026-42504 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5038
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.11, 1.26.4 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-42504 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:108e286eda8caed79b930d2e8d93be406d7eaa44b1717d3a4c1a
│                        │      │                   52b5d89ff456 
│                        │      ├ Title           : mime: golang: Golang MIME: Denial of Service via
│                        │      │                   maliciously-crafted MIME header 
│                        │      ├ Description     : Decoding a maliciously-crafted MIME header containing many
│                        │      │                   invalid encoded-words can consume excessive CPU. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-407
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 2 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                    
│                        │      │                  ─────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:65886             
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67148             
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-42504        
│                        │      │                  https://bugzilla.redhat.com/2344219                          
│                        │      │                  https://bugzilla.redhat.com/2456333                          
│                        │      │                  https://bugzilla.redhat.com/2467809                          
│                        │      │                  https://bugzilla.redhat.com/2484204                          
│                        │      │                  https://bugzilla.redhat.com/2484830                          
│                        │      │                  https://bugzilla.redhat.com/2493622                          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2456333          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2456339          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467809          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467820          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467822          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2480756          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2484204          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515840          
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-32280
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-32281
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33811
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-39820
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-39821
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-42499
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-42504
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56859
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-67148.html          
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:65886                
│                        │      │                  https://go.dev/cl/774481                                     
│                        │      │                  https://go.dev/issue/79217                                   
│                        │      │                  https://groups.google.com/g/golang-announce/c/tKs3rmcBcKw    
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-42504.html             
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-69308.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-42504              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5038                         
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-42504              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-06-02T23:16:37.927Z 
│                        │      ╰ LastModifiedDate: 2026-07-22T19:10:00.12Z 
│                        ├ [38] ╭ VulnerabilityID : CVE-2026-46600 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5942
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-46600 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:52d37e837d42143f16c6ee381f33b47689a9b633763341af12e3
│                        │      │                   984ead1d2c7f 
│                        │      ├ Title           : golang.org/x/net/dns/dnsmessage:
│                        │      │                   golang.org/x/net/dns/dnsmessage: Denial of Service via
│                        │      │                   invalid DNS record parsing 
│                        │      ├ Description     : Parsing an invalid SVCB or HTTPS RR can panic when the size
│                        │      │                    of a parameter value overflows the message buffer. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-125
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ azure  : 2 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ╰ redhat : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-46600    
│                        │      │                  https://go.dev/cl/786345                                 
│                        │      │                  https://go.dev/issue/79795                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-46600          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5942                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-46600          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-07-21T20:17:01.213Z 
│                        │      ╰ LastModifiedDate: 2026-10-24T19:10:00.127Z 
│                        ├ [39] ╭ VulnerabilityID : CVE-2026-56853 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6089
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.13, 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56853 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:cbaa4c6bfad30273509b9810a045587d8ba0dc5ca7c35ad88288
│                        │      │                   ce81be85a60e 
│                        │      ├ Title           : net/http: golang: Go net/http: Unencrypted HTTP/2
│                        │      │                   connections vulnerable to Denial of Service 
│                        │      ├ Description     : When a server is configured to support unencrypted HTTP/2,
│                        │      │                   it reads a few bytes from each new connection to see if
│                        │      │                   they contain the HTTP/2 client preface. ReadHeaderTimeout
│                        │      │                   is unexpectedly not being applied when doing this. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66016              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98502              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56853         
│                        │      │                  https://bugzilla.redhat.com/2315719                           
│                        │      │                  https://bugzilla.redhat.com/2341751                           
│                        │      │                  https://bugzilla.redhat.com/2467820                           
│                        │      │                  https://bugzilla.redhat.com/2480756                           
│                        │      │                  https://bugzilla.redhat.com/2515815                           
│                        │      │                  https://bugzilla.redhat.com/2515820                           
│                        │      │                  https://bugzilla.redhat.com/2515827                           
│                        │      │                  https://bugzilla.redhat.com/2515838                           
│                        │      │                  https://bugzilla.redhat.com/2515839                           
│                        │      │                  https://bugzilla.redhat.com/2515840                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-66016.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98502                 
│                        │      │                  https://go.dev/cl/795540                                      
│                        │      │                  https://go.dev/issue/80205                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-56853.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98610.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56853               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6089                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56853               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:22.093Z 
│                        │      ╰ LastModifiedDate: 2026-09-03T16:37:52.17Z 
│                        ├ [40] ╭ VulnerabilityID : CVE-2026-56858 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6091
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.13, 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56858 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:73c3e76cb2dd34effed238bb4d4f0fcdb8e429c45d75d8049bb8
│                        │      │                   0db48c9b64a8 
│                        │      ├ Title           : html/template: golang: Go html/template: Cross-Site
│                        │      │                   Scripting via pathological input 
│                        │      ├ Description     : Previously, pathological inputs could close an unescaped
│                        │      │                   '/' early, allowing for attack-controlled data to inject
│                        │      │                   arbitrary content, potentially leading to XSS. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                 
│                        │      │                  ──────
│                        │      │                  CWE-79
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 2 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 2 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I
│                        │      │                  │         │           :L/A:N 
│                        │      │                  │         ╰ V3Score : 6.1 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I
│                        │      │                            │           :H/A:N 
│                        │      │                            ╰ V3Score : 8.1 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66016              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98479              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56858         
│                        │      │                  https://bugzilla.redhat.com/2315719                           
│                        │      │                  https://bugzilla.redhat.com/2341751                           
│                        │      │                  https://bugzilla.redhat.com/2467820                           
│                        │      │                  https://bugzilla.redhat.com/2480756                           
│                        │      │                  https://bugzilla.redhat.com/2515815                           
│                        │      │                  https://bugzilla.redhat.com/2515820                           
│                        │      │                  https://bugzilla.redhat.com/2515827                           
│                        │      │                  https://bugzilla.redhat.com/2515838                           
│                        │      │                  https://bugzilla.redhat.com/2515839                           
│                        │      │                  https://bugzilla.redhat.com/2515840                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-66016.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98479                 
│                        │      │                  https://go.dev/cl/807100                                      
│                        │      │                  https://go.dev/issue/80435                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-56858.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98579.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56858               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6091                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56858               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:22.207Z 
│                        │      ╰ LastModifiedDate: 2026-09-03T16:37:52.17Z 
│                        ├ [41] ╭ VulnerabilityID : CVE-2026-56859 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6088
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.13, 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56859 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:eac9d8ce0274548464ed9101c5ffe9754eab70a3cc16abc0c830
│                        │      │                   56f762a8edf3 
│                        │      ├ Title           : encoding/xml: golang: Go: Denial of Service via XML
│                        │      │                   decoding recursion depth issue 
│                        │      ├ Description     : Previously, DecodeElement would reset the depth counter
│                        │      │                   causing it to never fire; this could lead to stack
│                        │      │                   exhaustion. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                    
│                        │      │                  ─────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:66016             
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98447             
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56859        
│                        │      │                  https://bugzilla.redhat.com/2315719                          
│                        │      │                  https://bugzilla.redhat.com/2341751                          
│                        │      │                  https://bugzilla.redhat.com/2467820                          
│                        │      │                  https://bugzilla.redhat.com/2480756                          
│                        │      │                  https://bugzilla.redhat.com/2515815                          
│                        │      │                  https://bugzilla.redhat.com/2515820                          
│                        │      │                  https://bugzilla.redhat.com/2515827                          
│                        │      │                  https://bugzilla.redhat.com/2515838                          
│                        │      │                  https://bugzilla.redhat.com/2515839                          
│                        │      │                  https://bugzilla.redhat.com/2515840                          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2467809          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515840          
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-42499
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56859
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-66016.html          
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98447                
│                        │      │                  https://github.com/golang/go/issues/80481                    
│                        │      │                  https://go.dev/cl/803320                                     
│                        │      │                  https://go.dev/issue/80481                                   
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI    
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-56859.html             
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98554.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56859              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6088                         
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1               
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56859              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:22.32Z 
│                        │      ╰ LastModifiedDate: 2026-09-03T16:37:52.17Z 
│                        ├ [42] ╭ VulnerabilityID : CVE-2026-56860 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6218
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.13, 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56860 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:5d4f2bbb2d5da85d5af96a05e810e095a240ea77cc77b15c58dd
│                        │      │                   59a023d14236 
│                        │      ├ Title           : net/url: golang: golang net/url: Denial of Service from
│                        │      │                   quadratic complexity in path resolution 
│                        │      ├ Description     : Previously, resolving relative paths containing parent
│                        │      │                   directory ('..') segments performed string conversions and
│                        │      │                   buffer rewrites on each step, resulting in quadratic time
│                        │      │                   complexity and high memory allocation overhead. Now, path
│                        │      │                   resolution operates on a byte buffer using index-based
│                        │      │                   backtracking for '..' segments, eliminating the quadratic
│                        │      │                   time complexity and significantly reducing memory
│                        │      │                   allocations. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-407
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 2 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 2 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 5.9 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67161              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98479              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56860         
│                        │      │                  https://bugzilla.redhat.com/2515815                           
│                        │      │                  https://bugzilla.redhat.com/2515820                           
│                        │      │                  https://bugzilla.redhat.com/2515839                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-67161.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98479                 
│                        │      │                  https://go.dev/cl/803681                                      
│                        │      │                  https://go.dev/issue/80494                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-56860.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98617.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56860               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6218                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56860               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:22.44Z 
│                        │      ╰ LastModifiedDate: 2026-09-03T16:37:52.17Z 
│                        ├ [43] ╭ VulnerabilityID : CVE-2026-56862 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6090
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.13, 1.26.6, 1.27.0-rc.3 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56862 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:e9053529b4ddf15a9e6fa71dbb767b2b2cb8acd5f452129828c9
│                        │      │                   b81f3923d564 
│                        │      ├ Title           : crypto/tls: golang: Golang crypto/tls: Denial of Service
│                        │      │                   via indefinite KeyUpdate messages 
│                        │      ├ Description     : Handshake messages, such as KeyUpdate, are always
│                        │      │                   considered as state-advancing, regardless of whether a
│                        │      │                   handshake has been completed or not. As a result, a
│                        │      │                   malicious client can keep sending KeyUpdate messages to
│                        │      │                   force the server to keep performing key derivation
│                        │      │                   operations indefinitely. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:67161              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98502              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56862         
│                        │      │                  https://bugzilla.redhat.com/2515815                           
│                        │      │                  https://bugzilla.redhat.com/2515820                           
│                        │      │                  https://bugzilla.redhat.com/2515839                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-67161.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98502                 
│                        │      │                  https://github.com/golang/go/issues/80528                     
│                        │      │                  https://go.dev/cl/804261                                      
│                        │      │                  https://go.dev/issue/80528                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/94pEornpRlI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-56862.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98617.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56862               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6090                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56862               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-08-13T22:17:22.55Z 
│                        │      ╰ LastModifiedDate: 2026-10-24T16:10:00.153Z 
│                        ├ [44] ╭ VulnerabilityID : CVE-2026-78667 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6609
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78667 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:2543b70e2d2830bba5e20030b7a29aa7e1427f2eb623efc5ec98
│                        │      │                   68ac74b3ff01 
│                        │      ├ Title           : net/http: golang: golang: Denial of Service via crafted
│                        │      │                   HTTP Range headers 
│                        │      ├ Description     : When parsing a Range header containing a large number of
│                        │      │                   small ranges, FileServer(FS), ServeContent, and
│                        │      │                   ServeFile(FS) can consume an excessive amount of CPU. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:89760              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98502              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78667         
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-89760.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98502                 
│                        │      │                  https://github.com/golang/go/issues/81858                     
│                        │      │                  https://go.dev/cl/847309                                      
│                        │      │                  https://go.dev/issue/81858                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78667.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98610.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78667               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6609                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78667               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.88Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.69Z 
│                        ├ [45] ╭ VulnerabilityID : CVE-2026-78669 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6611
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78669 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:053da399e83792b7e6112dde4a2b34933cb6d56a57d3e8ad29f3
│                        │      │                   5431f978d05e 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang.org/x/net/http2:
│                        │      │                   net/http: Denial of Service via excessive HTTP/2 SETTINGS
│                        │      │                   frames 
│                        │      ├ Description     : A malicious HTTP/2 peer can cause excessive CPU consumption
│                        │      │                    in the client or server by opening a large number of
│                        │      │                   streams and then sending many small SETTINGS frames
│                        │      │                   containing SETTINGS_INITIAL_WINDOW_SIZE values. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-405
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:88189              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98479              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78669         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78669                
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515820           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515838           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56858 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56860 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-89545 
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98479                 
│                        │      │                  https://github.com/golang/go/issues/81742                     
│                        │      │                  https://go.dev/cl/847186                                      
│                        │      │                  https://go.dev/cl/847308                                      
│                        │      │                  https://go.dev/issue/81742                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78669.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98617.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78669               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6611                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78669               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:04.01Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.857Z 
│                        ├ [46] ╭ VulnerabilityID : CVE-2026-97031 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6607
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97031 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:f8fbba30dd9065124bb8f05e2f5ebc4f35d7ec52ce979a8ffcd9
│                        │      │                   d49343845f58 
│                        │      ├ Title           : crypto/tls: golang: crypto/tls: Denial of Service via
│                        │      │                   multiple ECH outer extension references 
│                        │      ├ Description     : Multiple ECH outer extension references are not permitted
│                        │      │                   under RFC 9849; previously, a client could send a
│                        │      │                   well-crafted packet that could trigger memory exhaustion in
│                        │      │                    the server process by specifying multiple references. We
│                        │      │                   now reject these as malformed and curb the memory
│                        │      │                   amplification vector as a result. 
│                        │      ├ Severity        : HIGH 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-405
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 3 
│                        │      │                  ╰ rocky      : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:88189              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98502              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-97031         
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-88189.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98502                 
│                        │      │                  https://go.dev/cl/847312                                      
│                        │      │                  https://go.dev/issue/81855                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-97031.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98610.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97031               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6607                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-97031               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:06.037Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T16:35:35.9Z 
│                        ├ [47] ╭ VulnerabilityID : CVE-2026-42505 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5856
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.12, 1.26.5, 1.27.0-rc.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-42505 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:9e6dc5b7b2ccf1d6f43f5ddf50ae40a0a1c14af254fa366840c9
│                        │      │                   43866709a19d 
│                        │      ├ Title           : crypto/tls: golang: Go crypto/tls: Information disclosure
│                        │      │                   in Encrypted Client Hello 
│                        │      ├ Description     : Handshakes which used Encrypted Client Hello could be
│                        │      │                   de-anonymized by a passive network observer due to a
│                        │      │                   disclosure of pre-shared key identities in the unencrypted
│                        │      │                   client hello. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-201
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 2 
│                        │      │                  ├ azure  : 2 
│                        │      │                  ├ bitnami: 2 
│                        │      │                  ├ photon : 2 
│                        │      │                  ╰ redhat : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I
│                        │      │                  │         │           :N/A:N 
│                        │      │                  │         ╰ V3Score : 5.3 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I
│                        │      │                            │           :N/A:N 
│                        │      │                            ╰ V3Score : 5.3 
│                        │      ├ References                                                                
│                        │      │                  ─────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:38995         
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-42505    
│                        │      │                  https://bugzilla.redhat.com/2480756                      
│                        │      │                  https://bugzilla.redhat.com/2484207                      
│                        │      │                  https://bugzilla.redhat.com/2498152                      
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-38995.html      
│                        │      │                  https://go.dev/cl/775960                                 
│                        │      │                  https://go.dev/issue/79282                               
│                        │      │                  https://groups.google.com/g/golang-announce/c/OrmQE_Yp5Sc
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-42505          
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5856                     
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-42505          
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-07-08T17:17:21.497Z 
│                        │      ╰ LastModifiedDate: 2026-10-25T17:10:00.197Z 
│                        ├ [48] ╭ VulnerabilityID : CVE-2026-42507 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-5039
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.25.11, 1.26.4 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-42507 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:55121fd809aee72658a8d6c214d71567f23672740b99c27cc0c0
│                        │      │                   84b157d85d80 
│                        │      ├ Title           : net/textproto: golang: Golang net/textproto: Misleading
│                        │      │                   error messages via input injection 
│                        │      ├ Description     : When returning errors, functions in the net/textproto
│                        │      │                   package would include its input as part of the error. This
│                        │      │                   might allow an attacker to inject misleading content to
│                        │      │                   errors that are printed or logged. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 2 
│                        │      │                  ├ azure      : 2 
│                        │      │                  ├ bitnami    : 2 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ photon     : 2 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ╰ rocky      : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :L/A:N 
│                        │      │                  │         ╰ V3Score : 5.3 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :L/A:N 
│                        │      │                            ╰ V3Score : 5.3 
│                        │      ├ References                                                                    
│                        │      │                  ─────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:29981             
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:38995             
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-42507        
│                        │      │                  https://bugzilla.redhat.com/2480756                          
│                        │      │                  https://bugzilla.redhat.com/2484207                          
│                        │      │                  https://bugzilla.redhat.com/2498152                          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2484205          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2484207          
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27145
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-42507
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-38995.html          
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:29981                
│                        │      │                  https://go.dev/cl/777060                                     
│                        │      │                  https://go.dev/issue/79346                                   
│                        │      │                  https://groups.google.com/g/golang-announce/c/tKs3rmcBcKw    
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-42507.html             
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-29981.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-42507              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-5039                         
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-42507              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-06-02T23:16:38.027Z 
│                        │      ╰ LastModifiedDate: 2026-07-22T19:10:00.12Z 
│                        ├ [49] ╭ VulnerabilityID : CVE-2026-56866 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6605
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56866 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:c6028a7fb2ec8cec296933334f7ad668f72c1282667c6596c2d3
│                        │      │                   150a1b876d9f 
│                        │      ├ Title           : net/http: golang: golang: Cross-user response poisoning via
│                        │      │                    desynchronized HTTP CONNECT connections 
│                        │      ├ Description     : When http.Transport sends an HTTP/1 CONNECT request with a
│                        │      │                   non-empty Request.Body, it writes the body directly to the
│                        │      │                   connection without framing after the request headers. If
│                        │      │                   the server rejects the CONNECT request with a non-2xx
│                        │      │                   keep-alive response, Transport returns the connection to
│                        │      │                   the idle pool. Because CONNECT requests do not have a
│                        │      │                   request body, the server may interpret the trailing body
│                        │      │                   bytes as a subsequent pipelined HTTP/1.1 request on the
│                        │      │                   connection, leaving the pooled connection desynchronized
│                        │      │                   and causing the next caller that reuses it to read the
│                        │      │                   response to the injected request. In reverse proxies
│                        │      │                   (including httputil.ReverseProxy) that forward CONNECT
│                        │      │                   requests through a shared Transport, this can lead to
│                        │      │                   cross-user response poisoning. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-444
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 3 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ├ photon : 3 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I
│                        │      │                  │         │           :N/A:N 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I
│                        │      │                            │           :L/A:N 
│                        │      │                            ╰ V3Score : 6.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-56866         
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-121876
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81740                     
│                        │      │                  https://go.dev/cl/847306                                      
│                        │      │                  https://go.dev/issue/81740                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56866               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6605                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-56866               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:01.62Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T16:35:35.9Z 
│                        ├ [50] ╭ VulnerabilityID : CVE-2026-78659 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6603
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78659 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:5859b43da34c02be5b054fdc3aae6231ab5f2f2687c4bd7a33fa
│                        │      │                   81deaa80e481 
│                        │      ├ Title           : net/http: golang.org/x/net/http2: golang: net/http: Denial
│                        │      │                   of Service via HTTP/2 trailer header memory exhaustion 
│                        │      ├ Description     : When "Trailer" headers are sent by a client, the HTTP
│                        │      │                   server internally uses the header values to populate the
│                        │      │                   Request.Trailer map passed to the server handler. Because
│                        │      │                   Request.Trailer is a map, each entry incurs memory
│                        │      │                   overhead. For HTTP/2 servers, a malicious client can
│                        │      │                   exploit this by sending a "Trailer" header that declares a
│                        │      │                   large number of fields, causing the server to allocate a
│                        │      │                   disproportionate amount of memory while bypassing
│                        │      │                   Server.MaxHeaderValueCount and Server.MaxHeaderBytes
│                        │      │                   limits. This exploit is not applicable for HTTP/1 servers,
│                        │      │                   which do not support multiplexing a large number of
│                        │      │                   requests over one TCP connection, and whose
│                        │      │                   Server.MaxHeaderBytes are calculated differently. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-405
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78659         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78659                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81857                     
│                        │      │                  https://go.dev/cl/847185                                      
│                        │      │                  https://go.dev/cl/847314                                      
│                        │      │                  https://go.dev/issue/81857                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78659.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-104779.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78659               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6603                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78659               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.27Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T16:35:35.9Z 
│                        ├ [51] ╭ VulnerabilityID : CVE-2026-78660 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6610
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78660 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:35c827fb13650a69ba053c98b7dc79f928f73a14fee85dbeaff9
│                        │      │                   ee5903705ff8 
│                        │      ├ Title           : net/http: golang: golang.org/x/net/http2: net/http: HTTP
│                        │      │                   response smuggling via malformed HTTP/2 framing headers 
│                        │      ├ Description     : Historically, we have been rather lax about malformed
│                        │      │                   framing-related headers in our HTTP/2 implementation, as
│                        │      │                   they cannot interfere with HTTP/2 framing. However, this
│                        │      │                   makes it possible for our HTTP/2 implementation to forward
│                        │      │                   responses containing such headers to an HTTP/1 client when
│                        │      │                   acting as a reverse proxy. If the HTTP/1 client also does
│                        │      │                   not behave strictly enough, this can result in response
│                        │      │                   smuggling. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-444
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ azure      : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ photon     : 3 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :H/A:N 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :H/A:N 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78660         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78660                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81115                     
│                        │      │                  https://go.dev/cl/835145                                      
│                        │      │                  https://go.dev/cl/836385                                      
│                        │      │                  https://go.dev/issue/81115                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-78660.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-103499.html         
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78660               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6610                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78660               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.51Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.243Z 
│                        ├ [52] ╭ VulnerabilityID : CVE-2026-78663 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6612
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-78663 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:df199d14b6631ab1c4e78b141a12cb35ca18e0f1b183249acc67
│                        │      │                   bc5a25277e5d 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang:
│                        │      │                   golang.org/x/net/http2: golang: flow control limit bypass
│                        │      │                   via double refund in HTTP/2 server 
│                        │      ├ Description     : The HTTP/2 server can refund connection-level flow control
│                        │      │                   twice for the same data: Once when a client resets a stream
│                        │      │                    (refunding data for any sent-but-unread portion of the
│                        │      │                   stream), and again when a request handler reads the
│                        │      │                   buffered data. A malicious client can exploit this to
│                        │      │                   bypass the configured connection-level flow control limit
│                        │      │                   (MaxReceiveBufferPerConnection). Total buffered data is
│                        │      │                   still limited by the concurrent stream limit and
│                        │      │                   stream-level flow control. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-675
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 2 
│                        │      │                  ├ azure  : 3 
│                        │      │                  ├ bitnami: 4 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :H/A:H 
│                        │      │                  │         ╰ V3Score : 9.1 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:L 
│                        │      │                            ╰ V3Score : 5.3 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-78663         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-78663                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81743                     
│                        │      │                  https://go.dev/cl/847187                                      
│                        │      │                  https://go.dev/cl/847310                                      
│                        │      │                  https://go.dev/issue/81743                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-78663               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6612                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-78663               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:03.647Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:49.42Z 
│                        ├ [53] ╭ VulnerabilityID : CVE-2026-94439 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6613
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94439 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:7c91e512c3ca896a63121de20c1f21ff124815efbc157a41598f
│                        │      │                   1d64c513c66a 
│                        │      ├ Title           : net/http: golang: net/http: HTTP request smuggling via
│                        │      │                   improper handling of HTTP/1 CONNECT responses 
│                        │      ├ Description     : When an HTTP server handler sends a 2xx response to an
│                        │      │                   HTTP/1 CONNECT request and returns without hijacking the
│                        │      │                   connection, the server improperly continues to read and
│                        │      │                   serve requests from the connection. Since a 2xx response to
│                        │      │                    an HTTP/1 CONNECT converts the connection into a tunnel,
│                        │      │                   the server should not treat the connection as continuing to
│                        │      │                    contain HTTP. The impact of this misbehavior is mostly
│                        │      │                   limited to potential request smuggling, where an
│                        │      │                   intermediate proxy considers the data on the connection to
│                        │      │                   be tunneled and the server considers it to be HTTP. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-444
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 2 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ├ photon : 3 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I
│                        │      │                  │         │           :N/A:N 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I
│                        │      │                            │           :L/A:N 
│                        │      │                            ╰ V3Score : 6.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-94439         
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81744                     
│                        │      │                  https://go.dev/cl/847311                                      
│                        │      │                  https://go.dev/issue/81744                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-94439               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6613                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-94439               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:04.76Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:50.703Z 
│                        ├ [54] ╭ VulnerabilityID : CVE-2026-94440 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6608
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94440 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:9a9bc3bca8a210381ff1e7b4e6021ceddd5ac6ed791207430077
│                        │      │                   b5acf6786e2c 
│                        │      ├ Title           : net/textproto: mime/multipart: golang: golang: Denial of
│                        │      │                   Service via memory limit bypass in multipart form parsing[
│                        │      │                   m 
│                        │      ├ Description     : Parsing a multipart form can bypass memory limits and read
│                        │      │                   an arbitrarily long line into memory when the remaining
│                        │      │                   limit at the start of a part is less than 400 bytes. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-770
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 3 
│                        │      │                  ├ amazon     : 3 
│                        │      │                  ├ bitnami    : 3 
│                        │      │                  ├ oracle-oval: 3 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ├ rocky      : 3 
│                        │      │                  ╰ ubuntu     : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 7.5 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:88189              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:98502              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-94440         
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515815           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515827           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2515839           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-33818 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56853 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56862 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-88189.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:98502                 
│                        │      │                  https://github.com/golang/go/issues/81741                     
│                        │      │                  https://go.dev/cl/847307                                      
│                        │      │                  https://go.dev/issue/81741                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-94440.html              
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-98610.html          
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-94440               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6608                          
│                        │      │                  https://ubuntu.com/security/notices/USN-8935-1                
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-94440               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:04.917Z 
│                        │      ╰ LastModifiedDate: 2026-10-09T17:16:50.907Z 
│                        ├ [55] ╭ VulnerabilityID : CVE-2026-94448 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6599
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-94448 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:cc372e722f7fe85ebb7210a8e96c1372bac1c157899c2f83be28
│                        │      │                   534a4e1c2e53 
│                        │      ├ Title           : html/template: golang: golang: cross-site scripting via
│                        │      │                   consecutive expressions in JavaScript template literals 
│                        │      ├ Description     : When a JavaScript template literal contains consecutive
│                        │      │                   expressions, the context tracking state was not properly
│                        │      │                   reset upon entering a new expression. We now ensure that
│                        │      │                   template-literal expression entries correctly reset context
│                        │      │                    variables so all subsequent regular expression literals
│                        │      │                   are accurately recognized and escaped. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                 
│                        │      │                  ──────
│                        │      │                  CWE-79
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 2 
│                        │      │                  ├ bitnami: 2 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ╰ rocky  : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I
│                        │      │                  │         │           :L/A:N 
│                        │      │                  │         ╰ V3Score : 6.1 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I
│                        │      │                            │           :L/A:N 
│                        │      │                            ╰ V3Score : 6.1 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-94448         
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://go.dev/cl/839866                                      
│                        │      │                  https://go.dev/issue/81821                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-94448               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6599                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-94448               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:05.3Z 
│                        │      ╰ LastModifiedDate: 2026-10-15T16:18:24.327Z 
│                        ├ [56] ╭ VulnerabilityID : CVE-2026-97030 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6600
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97030 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:18a0994402db29badbdef6942a009d643edc2247231a57e8551e
│                        │      │                   c07cea6e5943 
│                        │      ├ Title           : html/template: golang: html/template: Cross-site scripting
│                        │      │                   via improper escaping of yield keyword 
│                        │      ├ Description     : A trusted template author may have previously written a
│                        │      │                   valid template wherein the use of the 'yield' keyword would
│                        │      │                    not be correctly escaped. We now ensure that valid keyword
│                        │      │                    uses are escaped and non-keyword uses are not escaped. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                 
│                        │      │                  ──────
│                        │      │                  CWE-79
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 2 
│                        │      │                  ├ bitnami: 2 
│                        │      │                  ├ photon : 2 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ╰ rocky  : 3 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I
│                        │      │                  │         │           :L/A:N 
│                        │      │                  │         ╰ V3Score : 6.1 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I
│                        │      │                            │           :L/A:N 
│                        │      │                            ╰ V3Score : 6.1 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-97030         
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://go.dev/cl/840925                                      
│                        │      │                  https://go.dev/issue/81823                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97030               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6600                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-97030               
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:05.91Z 
│                        │      ╰ LastModifiedDate: 2026-10-15T16:18:24.817Z 
│                        ├ [57] ╭ VulnerabilityID : CVE-2026-97032 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6617
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.9, 1.27.2 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97032 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:1ba7495c86dc7f9ddc180167ad30e669cffb21959a721a233469
│                        │      │                   9ca5f8fb1c4c 
│                        │      ├ Title           : net/http: net/http/internal/http2: golang:
│                        │      │                   golang.org/x/net/http2: net/http: Denial of Service via
│                        │      │                   concurrent HPACK encoder modification 
│                        │      ├ Description     : HTTP/2 servers could end up crashing due to inadvertently
│                        │      │                   modifying its HPACK encoder concurrently. This happens
│                        │      │                   because the server modifies the HPACK encoder from two
│                        │      │                   goroutines without synchronization: one uses the encoder to
│                        │      │                    encode a HEADERS frame as part of a response sent to a
│                        │      │                   client and the other modifies the encoder's table size when
│                        │      │                    handling a SETTINGS frame containing
│                        │      │                   SETTINGS_HEADER_TABLE_SIZE that a client sends. A malicious
│                        │      │                    client can repeatedly send a request while changing the
│                        │      │                   header table size to crash the server. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-362
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma   : 3 
│                        │      │                  ├ amazon : 3 
│                        │      │                  ├ azure  : 3 
│                        │      │                  ├ bitnami: 3 
│                        │      │                  ├ redhat : 2 
│                        │      │                  ├ rocky  : 3 
│                        │      │                  ╰ ubuntu : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 7.5 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 5.9 
│                        │      ├ References                                                                     
│                        │      │                  ──────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86196              
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:86203              
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-97032         
│                        │      │                  https://advisory.echohq.com/cve/CVE-2026-97032                
│                        │      │                  https://bugzilla.redhat.com/2548334                           
│                        │      │                  https://bugzilla.redhat.com/2548336                           
│                        │      │                  https://bugzilla.redhat.com/2548344                           
│                        │      │                  https://bugzilla.redhat.com/2556068                           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548334           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548335           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548336           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548337           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548338           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548339           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548340           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548341           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548342           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548343           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548344           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548345           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548346           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2548347           
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2556068           
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                  
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-111943
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-56866 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78659 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78660 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78663 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78667 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-78669 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94439 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94440 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94444 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94447 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-94448 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97030 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97031 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97032 
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-86203.html           
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:86196                 
│                        │      │                  https://github.com/golang/go/issues/81867                     
│                        │      │                  https://go.dev/cl/847188                                      
│                        │      │                  https://go.dev/cl/847313                                      
│                        │      │                  https://go.dev/issue/81867                                    
│                        │      │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI     
│                        │      │                  https://groups.google.com/g/golang-announce/c/ZPwCyRUuGBs     
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97032               
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6617                          
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-97032               
│                        │      │                  https://www.openwall.com/lists/oss-security/2026/10/08/9      
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-10-08T23:17:06.213Z 
│                        │      ╰ LastModifiedDate: 2026-10-15T16:18:24.967Z 
│                        ├ [58] ╭ VulnerabilityID : CVE-2026-97054 
│                        │      ├ VendorIDs                    
│                        │      │                  ────────────
│                        │      │                  GO-2026-6859
│                        │      │                  
│                        │      ├ PkgID           : stdlib@v1.26.3 
│                        │      ├ PkgName         : stdlib 
│                        │      ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                        │      │                  ╰ UID : 3dcf59cf5482f2c5 
│                        │      ├ InstalledVersion: v1.26.3 
│                        │      ├ FixedVersion    : 1.26.11, 1.27.4 
│                        │      ├ Status          : fixed 
│                        │      ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                        │      │                  │         427d73cc39c94286680d5 
│                        │      │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                        │      │                            47cad21b7d6ead91759cb 
│                        │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-97054 
│                        │      ├ DataSource       ╭ ID  : govulndb 
│                        │      │                  ├ Name: The Go Vulnerability Database 
│                        │      │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                        │      ├ Fingerprint     : sha256:a3b0042dbffe28c67be278a8a0bf40f5bb3739b52f1f3c2e73d6
│                        │      │                   8a0383e07b8a 
│                        │      ├ Title           : net/http: golang: net/http: Denial of Service via race
│                        │      │                   condition when handling oversized HTTP/1 requests 
│                        │      ├ Description     : For HTTP/1 servers, when MaxBytesReader's limit is
│                        │      │                   exceeded, "Connection: close" header is automatically set
│                        │      │                   without synchronization, which might race with another
│                        │      │                   header being set explicitly in the server handler. As a
│                        │      │                   result, an HTTP/1 server that utilizes MaxBytesReader or
│                        │      │                   MaxBytesHandler can crash due to runtime panic if its
│                        │      │                   handler reads the request body concurrently with writing
│                        │      │                   the response header. 
│                        │      ├ Severity        : MEDIUM 
│                        │      ├ CweIDs                  
│                        │      │                  ───────
│                        │      │                  CWE-362
│                        │      │                  CWE-820
│                        │      │                  
│                        │      ├ VendorSeverity   ╭ alma       : 2 
│                        │      │                  ├ amazon     : 2 
│                        │      │                  ├ bitnami    : 2 
│                        │      │                  ├ oracle-oval: 2 
│                        │      │                  ├ photon     : 2 
│                        │      │                  ├ redhat     : 2 
│                        │      │                  ╰ rocky      : 2 
│                        │      ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                        │      │                  │         │           :N/A:H 
│                        │      │                  │         ╰ V3Score : 5.9 
│                        │      │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I
│                        │      │                            │           :N/A:H 
│                        │      │                            ╰ V3Score : 5.9 
│                        │      ├ References                                                                    
│                        │      │                  ─────────────────────────────────────────────────────────────
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:102586            
│                        │      │                  https://access.redhat.com/errata/RHSA-2026:102592            
│                        │      │                  https://access.redhat.com/security/cve/CVE-2026-97054        
│                        │      │                  https://bugzilla.redhat.com/2571442                          
│                        │      │                  https://bugzilla.redhat.com/2571443                          
│                        │      │                  https://bugzilla.redhat.com/2571444                          
│                        │      │                  https://bugzilla.redhat.com/2571445                          
│                        │      │                  https://bugzilla.redhat.com/2571446                          
│                        │      │                  https://bugzilla.redhat.com/2571447                          
│                        │      │                  https://bugzilla.redhat.com/2571448                          
│                        │      │                  https://bugzilla.redhat.com/2571449                          
│                        │      │                  https://bugzilla.redhat.com/2571450                          
│                        │      │                  https://bugzilla.redhat.com/2571451                          
│                        │      │                  https://bugzilla.redhat.com/2571452                          
│                        │      │                  https://bugzilla.redhat.com/2571453                          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571442          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571443          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571444          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571445          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571446          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571447          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571448          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571449          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571450          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571451          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571452          
│                        │      │                  https://bugzilla.redhat.com/show_bug.cgi?id=2571453          
│                        │      │                  https://creativecommons.org/licenses/by/4.0/                 
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97033
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97034
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97035
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97036
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97037
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97038
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97039
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97040
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97041
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97042
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97043
│                        │      │                  https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-97054
│                        │      │                  https://errata.almalinux.org/8/ALSA-2026-102592.html         
│                        │      │                  https://errata.rockylinux.org/RLSA-2026:102586               
│                        │      │                  https://go.dev/cl/862185                                     
│                        │      │                  https://go.dev/issue/82563                                   
│                        │      │                  https://groups.google.com/g/golang-announce/c/iY8TY0wWgbM    
│                        │      │                  https://linux.oracle.com/cve/CVE-2026-97054.html             
│                        │      │                  https://linux.oracle.com/errata/ELSA-2026-102592.html        
│                        │      │                  https://nvd.nist.gov/vuln/detail/CVE-2026-97054              
│                        │      │                  https://pkg.go.dev/vuln/GO-2026-6859                         
│                        │      │                  https://www.cve.org/CVERecord?id=CVE-2026-97054              
│                        │      │                  
│                        │      ├ PublishedDate   : 2026-11-11T05:19:58.943Z 
│                        │      ╰ LastModifiedDate: 2026-11-16T16:17:56.29Z 
│                        ╰ [59] ╭ VulnerabilityID : CVE-2026-56857 
│                               ├ VendorIDs                    
│                               │                  ────────────
│                               │                  GO-2026-6604
│                               │                  
│                               ├ PkgID           : stdlib@v1.26.3 
│                               ├ PkgName         : stdlib 
│                               ├ PkgIdentifier    ╭ PURL: pkg:golang/stdlib@v1.26.3 
│                               │                  ╰ UID : 3dcf59cf5482f2c5 
│                               ├ InstalledVersion: v1.26.3 
│                               ├ FixedVersion    : 1.26.9, 1.27.2 
│                               ├ Status          : fixed 
│                               ├ Layer            ╭ Digest: sha256:372e062f6fc61235987689a703122e8191e956c45f4
│                               │                  │         427d73cc39c94286680d5 
│                               │                  ╰ DiffID: sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd443
│                               │                            47cad21b7d6ead91759cb 
│                               ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-56857 
│                               ├ DataSource       ╭ ID  : govulndb 
│                               │                  ├ Name: The Go Vulnerability Database 
│                               │                  ╰ URL : https://pkg.go.dev/vuln/ 
│                               ├ Fingerprint     : sha256:8a614a8be79e4e7325bdad768e85a311dcdd175fdf40f2cb0d90
│                               │                   2efa8f2e69a3 
│                               ├ Title           : os: golang: golang: Directory traversal via Windows
│                               │                   junction handling 
│                               ├ Description     : On Windows, when the target of Root.Mkdir or Root.MkdirAll
│                               │                   is a junction pointing to an empty location, the operation
│                               │                   can create a directory at the junction target even when
│                               │                   that target is located outside the root. This only applies
│                               │                   to operations where the last path component is a junction
│                               │                   (path/to/junction, but not path/junction/target). 
│                               ├ Severity        : LOW 
│                               ├ CweIDs                   
│                               │                  ────────
│                               │                  CWE-1386
│                               │                  
│                               ├ VendorSeverity   ╭ bitnami: 4 
│                               │                  ├ photon : 4 
│                               │                  ├ redhat : 1 
│                               │                  ╰ ubuntu : 2 
│                               ├ CVSS             ╭ bitnami ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I
│                               │                  │         │           :H/A:H 
│                               │                  │         ╰ V3Score : 9.8 
│                               │                  ╰ redhat  ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I
│                               │                            │           :L/A:N 
│                               │                            ╰ V3Score : 3.3 
│                               ├ References                                                                
│                               │                  ─────────────────────────────────────────────────────────
│                               │                  https://access.redhat.com/security/cve/CVE-2026-56857    
│                               │                  https://github.com/golang/go/issues/81739                
│                               │                  https://go.dev/cl/847305                                 
│                               │                  https://go.dev/issue/81739                               
│                               │                  https://groups.google.com/g/golang-announce/c/U2fTuyDJznI
│                               │                  https://nvd.nist.gov/vuln/detail/CVE-2026-56857          
│                               │                  https://pkg.go.dev/vuln/GO-2026-6604                     
│                               │                  https://www.cve.org/CVERecord?id=CVE-2026-56857          
│                               │                  https://www.openwall.com/lists/oss-security/2026/10/08/9 
│                               │                  
│                               ├ PublishedDate   : 2026-10-08T23:17:01.487Z 
│                               ╰ LastModifiedDate: 2026-10-09T16:35:35.9Z 
├ [16] ╭ Target : /etc/ssh/ssh_host_ecdsa_key 
│      ├ Class  : secret 
│      ╰ Secrets ─ [0] ╭ RuleID   : private-key 
│                      ├ Category : AsymmetricPrivateKey 
│                      ├ Severity : HIGH 
│                      ├ Title    : Asymmetric Private Key 
│                      ├ StartLine: 2 
│                      ├ EndLine  : 8 
│                      ├ Code      ─ Lines Number│Content│IsCause│...
│                      │                   ──────┼───────┼───────┼...
│                      │                   1     │-----BE│false  │...
│                      │                         │GIN    │       │...
│                      │                         │OPENSSH│       │...
│                      │                         │PRIVATE│       │...
│                      │                         │KEY----│       │...
│                      │                         │-      │       │...
│                      │                   2     │*******│true   │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                   3     │*******│true   │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                   4     │*******│true   │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                   5     │*******│true   │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                   6     │*******│true   │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                   7     │*******│true   │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                         │*******│       │...
│                      │                   8     │*******│true   │...
│                      │                         │*******│       │...
│                      │                         │**     │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                   9     │-----EN│false  │...
│                      │                         │D      │       │...
│                      │                         │OPENSSH│       │...
│                      │                         │PRIVATE│       │...
│                      │                         │KEY----│       │...
│                      │                         │-      │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                         │       │       │...
│                      │                   
│                      ├ Match    : ********************************************************************** 
│                      ├ Layer     ╭ Digest   : sha256:372e062f6fc61235987689a703122e8191e956c45f4427d73cc39c94
│                      │           │            286680d5 
│                      │           ├ DiffID   : sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd44347cad21b7d6ea
│                      │           │            d91759cb 
│                      │           ╰ CreatedBy: COPY / / # buildkit 
│                      ╰ Offset   : 36 
├ [17] ╭ Target : /etc/ssh/ssh_host_ed25519_key 
│      ├ Class  : secret 
│      ╰ Secrets ─ [0] ╭ RuleID   : private-key 
│                      ├ Category : AsymmetricPrivateKey 
│                      ├ Severity : HIGH 
│                      ├ Title    : Asymmetric Private Key 
│                      ├ StartLine: 2 
│                      ├ EndLine  : 6 
│                      ├ Code      ─ Lines Number│Content│IsCause│Annotation│Truncated│Highlighted│FirstCause│...
│                      │                   ──────┼───────┼───────┼──────────┼─────────┼───────────┼──────────┼...
│                      │                   1     │-----BE│false  │          │false    │-----BEGIN │false     │...
│                      │                         │GIN    │       │          │         │OPENSSH    │          │...
│                      │                         │OPENSSH│       │          │         │PRIVATE    │          │...
│                      │                         │PRIVATE│       │          │         │KEY-----   │          │...
│                      │                         │KEY----│       │          │         │           │          │...
│                      │                         │-      │       │          │         │           │          │...
│                      │                   2     │*******│true   │          │false    │***********│true      │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │****       │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                   3     │*******│true   │          │false    │***********│false     │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │****       │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                   4     │*******│true   │          │false    │***********│false     │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │****       │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                   5     │*******│true   │          │false    │***********│false     │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │****       │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                   6     │*******│true   │          │false    │***********│false     │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │***********│          │...
│                      │                         │*******│       │          │         │*          │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │*******│       │          │         │           │          │...
│                      │                         │       │       │          │         │           │          │...
│                      │                         │       │       │          │         │           │          │...
│                      │                   7     │-----EN│false  │          │false    │-----END   │false     │...
│                      │                         │D      │       │          │         │OPENSSH    │          │...
│                      │                         │OPENSSH│       │          │         │PRIVATE    │          │...
│                      │                         │PRIVATE│       │          │         │KEY-----   │          │...
│                      │                         │KEY----│       │          │         │           │          │...
│                      │                         │-      │       │          │         │           │          │...
│                      │                         │       │       │          │         │           │          │...
│                      │                         │       │       │          │         │           │          │...
│                      │                         │       │       │          │         │           │          │...
│                      │                         │       │       │          │         │           │          │...
│                      │                   
│                      ├ Match    : ********************************************************************** 
│                      ├ Layer     ╭ Digest   : sha256:372e062f6fc61235987689a703122e8191e956c45f4427d73cc39c94
│                      │           │            286680d5 
│                      │           ├ DiffID   : sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd44347cad21b7d6ea
│                      │           │            d91759cb 
│                      │           ╰ CreatedBy: COPY / / # buildkit 
│                      ╰ Offset   : 36 
╰ [18] ╭ Target : /etc/ssh/ssh_host_rsa_key 
       ├ Class  : secret 
       ╰ Secrets ─ [0] ╭ RuleID   : private-key 
                       ├ Category : AsymmetricPrivateKey 
                       ├ Severity : HIGH 
                       ├ Title    : Asymmetric Private Key 
                       ├ StartLine: 2 
                       ├ EndLine  : 37 
                       ├ Code      ─ Lines Number                                               │Content│IsCause│...
                       │                   ─────────────────────────────────────────────────────┼───────┼───────┼...
                       │                   1                                                    │-----BE│false  │...
                       │                                                                        │GIN    │       │...
                       │                                                                        │OPENSSH│       │...
                       │                                                                        │PRIVATE│       │...
                       │                                                                        │KEY----│       │...
                       │                                                                        │-      │       │...
                       │                   2                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   3                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   4                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   5                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   6                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   7                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   8                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   9                                                    │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   10                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   11                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   12                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   13                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   14                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   15                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   16                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   17                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   18                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   19                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   20                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   21                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   https://access.redhat.com/security/cve/CVE-2026-88822│*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   23                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   24                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   25                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   26                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   27                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   28                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   29                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   30                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   31                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   32                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   33                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   34                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   35                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   36                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                   37                                                   │*******│true   │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*******│       │...
                       │                                                                        │*****  │       │...
                       │                                                                        │       │       │...
                       │                                                                        │       │       │...
                       │                   38                                                   │-----EN│false  │...
                       │                                                                        │D      │       │...
                       │                                                                        │OPENSSH│       │...
                       │                                                                        │PRIVATE│       │...
                       │                                                                        │KEY----│       │...
                       │                                                                        │-      │       │...
                       │                                                                        │       │       │...
                       │                                                                        │       │       │...
                       │                                                                        │       │       │...
                       │                                                                        │       │       │...
                       │                   
                       ├ Match    : ********************************************************************** 
                       ├ Layer     ╭ Digest   : sha256:372e062f6fc61235987689a703122e8191e956c45f4427d73cc39c94
                       │           │            286680d5 
                       │           ├ DiffID   : sha256:b087c1c1bcf5ad9c6970ad18dd322570c37acfbd44347cad21b7d6ea
                       │           │            d91759cb 
                       │           ╰ CreatedBy: COPY / / # buildkit 
                       ╰ Offset   : 36 
```

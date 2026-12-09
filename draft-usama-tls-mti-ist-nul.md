---
title: "TLS MTI is NUL"
abbrev: "MTI is NUL"
category: info

docname: draft-usama-tls-mti-ist-nul-latest
updates: 9846
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Transport Layer Security"
venue:
  group: "Transport Layer Security"
  type: "Working Group"
  mail: "tls@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/tls/"
  github: "muhammad-usama-sardar/tls-mti-is-nul"
  latest: "https://muhammad-usama-sardar.github.io/tls-mti-is-nul/draft-usama-tls-mti-ist-nul.html"

author:
 -
    fullname: "Muhammad Usama Sardar"
    organization: TU Dresden
    email: "muhammad_usama.sardar@tu-dresden.de"

normative:
  rfc9846: DOI.10.17487/RFC9846
  RFC5246:

informative:

...

--- abstract

Mandatory-To-Implement (MTI) cipher suites in TLS 1.2 and 1.3 specifications are not post-quantum secure.
Moreover, there might be times when the MTI cipher suites in TLS 1.2 and 1.3 specifications served a good purpose of providing a helpful interoperability baseline. It no longer seems to be the case. It is nowadays seen mostly in appeals and disputes. Therefore, there are no MTI cipher suites now.


--- middle

# Introduction {#intro}

MTI cipher suites in {{RFC5246}} and {{rfc9846}} are not post-quantum secure.
Moreover, in general, formal analysis enthusiasts, specification authors, and even implementers alike do not seem to benefit from MTI cipher suites. Rather it has become a source of disputes within the working group. Such disputes often ignore the starting clause in both Section 9 and 9.1 of {{RFC5246}} and {{rfc9846}}, respectively:

> "In the absence of an application profile standard specifying otherwise [...]"

To keep the working group focused on productive discussions, there are no MTI cipher suites now.
That is, compliance with TLS 1.2 and 1.3 specifications no longer rests on the cipher suites in Section 9 and 9.1 of {{RFC5246}} and {{rfc9846}}, respectively.


# Security Considerations {#security}

MTI cipher suites in {{RFC5246}} and {{rfc9846}} are not post-quantum secure.
Forcing unused MTI cipher suites may add code size and attack surface without improving interoperability in the deployments.
Security considerations of {{rfc9846}} and {{RFC5246}} and the corresponding updates remain valid.


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

The author is funded by German Research Foundation ("Deutsche Forschungsgemeinschaft.")

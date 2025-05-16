This is a list of references that may be helpful in designing bpmail.

## Gatewaying BP between IP networks
* Blanchet, M., "Encapsulation of Email over Delay-Tolerant Networks(DTN) using the Bundle Protocol", Work in Progress, Internet-Draft, draft-blanchet-dtn-email-over-bp-05, 31 March 2025, https://datatracker.ietf.org/doc/draft-blanchet-dtn-email-over-bp/05/. 
* Interplanetary Networking Special Interest Group, "Solar System Internet Architecture and Governance", September 2023, https://drive.google.com/file/d/1anMcVEqXjNtk5gdo_qce28SowusXKkfi/view.
  * "Appendix B – Use Cases of IP, Email and HTTP" is most relevant for bpmail.
* Johnson, S. M., "An Interplanetary DNS Model", Work in Progress, Internet-Draft, draft-johnson-dtn-interplanetary-dns-04, 20 March 2025, https://datatracker.ietf.org/doc/draft-johnson-dtn-interplanetary-dns/04/.
  * This is the DNS model that bpmail assumes exists.
* Johnson, S. M., "A method for delivery of SMTP messages over Bundle Protocol networks", Work in Progress, Internet-Draft, draft-johnson-dtn-interplanetary-smtp-01, 18 March 2025, https://datatracker.ietf.org/doc/draft-johnson-dtn-interplanetary-smtp/01/.
* Johnson, S. M., "DNS Resource Records for DTN Overlays", Work in Progress, Internet-Draft, draft-johnson-dns-ipn-cla-07, 1 July 2024, https://datatracker.ietf.org/doc/draft-johnson-dns-ipn-cla/07/.

## Email
* [RFC 2442] Freed, N., Newman, D., Belissent, J., and M. Hoy, "The Batch SMTP Media Type", RFC 2442, DOI 10.17487/RFC2442, November 1998, https://www.rfc-editor.org/info/rfc2442.
  * This is useful to learn about the idea of freezing and thawing SMTP transactions, but it doesn't provide examples of batch SMTP objects and is a legacy RFC, so bpmail does not follow this specification.
* [RFC 2033] Myers, J., "Local Mail Transfer Protocol", RFC 2033, DOI 10.17487/RFC2033, October 1996, https://www.rfc-editor.org/info/rfc2033.
* [RFC 5321] Klensin, J., "Simple Mail Transfer Protocol", RFC 5321, DOI 10.17487/RFC5321, October 2008, https://www.rfc-editor.org/info/rfc5321.
* [RFC 5322] Resnick, P., Ed., "Internet Message Format", RFC 5322, DOI 10.17487/RFC5322, October 2008, https://www.rfc-editor.org/info/rfc5322.
* [RFC 7489] Kucherawy, M., Ed., and E. Zwicky, Ed., "Domain-based Message Authentication, Reporting, and Conformance (DMARC)", RFC 7489, DOI 10.17487/RFC7489, March 2015, https://www.rfc-editor.org/info/rfc7489.
* [RFC 9172] Birrane, E., III, and K. McKeever, "Bundle Protocol Security (BPSec)", RFC 9172, DOI 10.17487/RFC9172, January 2022, https://www.rfc-editor.org/info/rfc9172.




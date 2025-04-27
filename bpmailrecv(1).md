<table class="head">
  <tr>
    <td class="head-ltitle">BPMAILRECV(1)</td>
    <td class="head-vol">General Commands Manual</td>
    <td class="head-rtitle">BPMAILRECV(1)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">bpmailrecv</code> &#x2014;
    <span class="Nd">reception utility for data from
    <a class="Xr" href="bpmailsend(1)">bpmailsend(1)</a></span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">bpmailrecv</code></td>
    <td>[<code class="Fl">--allow-invalid-mime</code>]
      [<code class="Fl">--no-verify-ipn</code> | <code class="Fl">-s</code>
      <var class="Ar">dns_server_list</var>] [<code class="Fl">-t</code>
      <var class="Ar">topic_id</var>]</td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp"><code class="Nm">bpmailrecv</code> receives data sent from
    <a class="Xr" href="bpmailsend(1)">bpmailsend(1)</a> and outputs the message to standard output.
    &quot;Return-Path&quot; headers will be removed from messages that can be
    parsed as a MIME message.</p>
<p class="Pp"><code class="Nm">bpmailrecv</code> rejects messages that cannot be
    parsed as a MIME message by default. By default,
    <code class="Nm">bpmailrecv</code> requests IPN RRTYPE (264) records from
    the domains of the RFC5322.From addresses. If there are no records with the
    sending DTN node's node number, then the message will be rejected.</p>
<p class="Pp"><code class="Nm">bpmailrecv</code> must receive from the same
    Delay-Tolerant Payload Conditioning (DTPC) topic that
    <a class="Xr" href="bpmailsend(1)">bpmailsend(1)</a> is sending from. DTPC is implemented such
    that it must receive on service number 129, so an endpoint with this service
    number must be added in <a class="Xr">bpadmin(1)</a>.</p>
<p class="Pp">The options are:</p>
<dl class="Bl-tag">
  <dt id="allow-invalid-mime"><a class="permalink" href="#allow-invalid-mime" name="allow-invalid-mime"><code class="Fl">--allow-invalid-mime</code></a></dt>
  <dd>Do not reject messages that cannot be parsed as a MIME message. If data
      cannot be parsed as a MIME message, then IPN verification will not be
      performed.</dd>
  <dt id="no-verify-ipn"><a class="permalink" href="#no-verify-ipn" name="no-verify-ipn"><code class="Fl">--no-verify-ipn</code></a></dt>
  <dd>Accept a message without checking if there are IPN RRTYPE records for the
      RFC5322.From domains with the node number of the sending node.</dd>
  <dt id="s"><a class="permalink" href="#s" name="s"><code class="Fl">-s</code></a>
    <var class="Ar">dns_server_list</var></dt>
  <dd>Set the list of DNS servers to query from.
      <var class="Ar">dns_server_list</var> is a comma separated list of DNS
      servers. See <a class="Xr">ares_set_servers_csv(3)</a> for the description
      of available formats. By default, the name servers specified in
      <a class="Xr">resolv.conf(5)</a> or <a class="Xr">named.conf(5)</a> files
      are contacted.</dd>
  <dt id="t"><a class="permalink" href="#t" name="t"><code class="Fl">-t</code></a>
    <var class="Ar">topic_id</var></dt>
  <dd>Receive using the DTPC topic identified by <var class="Ar">topic_id</var>.
      By default, a topic ID of 25 is used.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="EXIT_STATUS"><a class="permalink" href="#EXIT_STATUS">EXIT
  STATUS</a></h1>
<p class="Pp">One of the following exit values will be returned:</p>
<dl class="Bl-tag">
  <dt id="EXIT_FAILURE"><a class="permalink" href="#EXIT_FAILURE" name="EXIT_FAILURE"><code class="Dv">EXIT_FAILURE</code></a></dt>
  <dd>The received message was rejected, the operation failed, or invalid usage.
      For example, <code class="Fl">--allow-invalid-mime</code> is not specified
      and the message cannot be parsed as a MIME message, the domains of the
      &quot;From&quot; addresses do not have IPN records with the source node's
      node number, or ION and <a class="Xr">dtpcadmin(1)</a> are not
      initialized.</dd>
  <dt id="EXIT_SUCCESS"><a class="permalink" href="#EXIT_SUCCESS" name="EXIT_SUCCESS"><code class="Dv">EXIT_SUCCESS</code></a></dt>
  <dd>Successful program execution.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="bpmailsend(1)">bpmailsend(1)</a>, <a class="Xr">bpadmin(1)</a>,
    <a class="Xr">dtpcadmin(1)</a>, <a class="Xr">ares_set_servers_csv(3)</a>,
    <a class="Xr">resolv.conf(5)</a>, <a class="Xr">named.conf(5)</a></p>
<p class="Pp"><span class="RsA">Scott M. Johnson</span>,
    <span class="RsT">A method for delivery of SMTP messages over Bundle
    Protocol networks.</span>, <i class="RsI">Internet Engineering Task
    Force</i>,
    <span class="RsR">draft-johnson-dtn-interplanetary-smtp-01</span>,
    <a class="RsU" href="https://datatracker.ietf.org/doc/draft-johnson-dtn-interplanetary-smtp/01/">https://datatracker.ietf.org/doc/draft-johnson-dtn-interplanetary-smtp/01/</a>,
    <span class="RsD">March 18, 2025</span>, <span class="RsO">Work in Progress,
    Internet-Draft</span>.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="BUGS"><a class="permalink" href="#BUGS">BUGS</a></h1>
<p class="Pp">Due to bpmail consisting of two utilities
    <a class="Xr" href="bpmailsend(1)">bpmailsend(1)</a> and <code class="Nm">bpmailrecv</code>, it
    is not possible to simultaneously send and receive with a single topic ID on
    a node. To work around this, the sending and receiving parties need to
    prenegotiate what topics will be used for sending and receiving. For
    example, one node could send at topic ID 1 and receive at topic ID 2, while
    the other node sends at topic ID 2 and receives at topic ID 1.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="SECURITY_CONSIDERATIONS"><a class="permalink" href="#SECURITY_CONSIDERATIONS">SECURITY
  CONSIDERATIONS</a></h1>
<p class="Pp">To alleviate spoofing, the sending and receiving nodes should have
    a BPSec policy to guarantee authenticity.</p>
</section>
</div>
<table class="foot">
  <tr>
    <td class="foot-date">April 26, 2025</td>
  </tr>
</table>
<table class="head">
  <tr>
    <td class="head-ltitle">BPMAILSEND(1)</td>
    <td class="head-vol">General Commands Manual</td>
    <td class="head-rtitle">BPMAILSEND(1)</td>
  </tr>
</table>
<div class="manual-text">
<section class="Sh">
<h1 class="Sh" id="NAME"><a class="permalink" href="#NAME">NAME</a></h1>
<p class="Pp"><code class="Nm">bpmailsend</code> &#x2014; <span class="Nd">send
    mail to be submitted at another network connected by bundle
  protocol</span></p>
</section>
<section class="Sh">
<h1 class="Sh" id="SYNOPSIS"><a class="permalink" href="#SYNOPSIS">SYNOPSIS</a></h1>
<table class="Nm">
  <tr>
    <td><code class="Nm">bpmailsend</code></td>
    <td>[<code class="Fl">-t</code> <var class="Ar">topic_id</var>]
      <var class="Ar">profile_id</var> <var class="Ar">dest_eid</var></td>
  </tr>
</table>
</section>
<section class="Sh">
<h1 class="Sh" id="DESCRIPTION"><a class="permalink" href="#DESCRIPTION">DESCRIPTION</a></h1>
<p class="Pp">The <code class="Nm">bpmailsend</code> utility provides
    functionality for the sending portion of bpmail.
    <code class="Nm">bpmailsend</code> reads data from standard input until EOF
    or until a null character (&#x2018;<code class="Li">\0</code>&#x2019;) is
    encountered. The data is sent with Delay-Tolerant Payload Conditioning
    (DTPC) on topic <var class="Ar">topic_id</var> with transmission profile
    <var class="Ar">profile_id</var> to the DTPC application receiving at
    endpoint <var class="Ar">dest_eid</var>.</p>
<p class="Pp">The specified <var class="Ar">profile_id</var> must be added with
    <a class="Xr">dtpcadmin(1)</a>. DTPC is implemented such that it must send
    with service number 128, so an endpoint with this service number must be
    added in <a class="Xr">bpadmin(1)</a> and <var class="Ar">dest_eid</var>
    must be that endpoint.</p>
<p class="Pp">The options are:</p>
<dl class="Bl-tag">
  <dt id="t"><a class="permalink" href="#t" name="t"><code class="Fl">-t</code></a>
    <var class="Ar">topic_id</var></dt>
  <dd>Send using the DTPC topic identified by <var class="Ar">topic_id</var>. By
      default, a topic ID of 25 is used.</dd>
</dl>
<p class="Pp">For most use cases, <code class="Nm">bpmailsend</code> will
    receive messages destined for recipients at the other side of a DTN link
    from a message transfer agent, and <a class="Xr" href="bpmailrecv(1)">bpmailrecv(1)</a> will be
    running at the other end of the link at endpoint
    <var class="Ar">dest_eid</var> and using topic
    <var class="Ar">topic_id</var> and will submit the data it receives from
    <code class="Nm">bpmailsend</code> to a message submission agent.</p>
</section>
<section class="Sh">
<h1 class="Sh" id="EXIT_STATUS"><a class="permalink" href="#EXIT_STATUS">EXIT
  STATUS</a></h1>
<p class="Pp">One of the following exit values will be returned:</p>
<dl class="Bl-tag">
  <dt id="EXIT_FAILURE"><a class="permalink" href="#EXIT_FAILURE" name="EXIT_FAILURE"><code class="Dv">EXIT_FAILURE</code></a></dt>
  <dd>The operation failed or invalid usage. For example,
      <var class="Ar">topic_id</var> is out of range or could not be opened,
      <var class="Ar">profile_id</var> is out of range, data could not be read
      from standard input, data is too large to send, or ION and
      <a class="Xr">dtpcadmin(1)</a> are not initialized.</dd>
  <dt id="EXIT_SUCCESS"><a class="permalink" href="#EXIT_SUCCESS" name="EXIT_SUCCESS"><code class="Dv">EXIT_SUCCESS</code></a></dt>
  <dd>Successful program execution.</dd>
</dl>
</section>
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
<p class="Pp"><a class="Xr" href="bpmailrecv(1)">bpmailrecv(1)</a>, <a class="Xr">bpadmin(1)</a>,
    <a class="Xr">dtpcadmin(1)</a></p>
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
    <code class="Nm">bpmailsend</code> and <a class="Xr" href="bpmailrecv(1)">bpmailrecv(1)</a>, it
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
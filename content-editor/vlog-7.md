# CC VLOG 7: Observability: What are logs?

## Hook

Did you know we have Sendmail to thank for centralized logging systems and log
standards?  If you have ever been exposed to Sendmail's CF and M4
configuration systems that should strike fear deep into your heart!  But
before you reach for the whiskey, let's give Eric Allman his due.  He wrote
Syslog in the early 1980s as part of the Sendmail project.  It quickly became
the de facto logging standard across Unix-like platforms, even network
equipment!  There was no official standard until almost 30 years later with
RFC 3164 and RFC 5424.  The latter is the current standard which was ratified
in 2009!

The power that made Syslog the de facto network standard?  Its simplicity.

## About Cardinality Cloud, LLC

- Jack Neely, Independent Observability Architect
- Owner, Cardinality Cloud, LLC
- Where Observability is leverage, not tax
- 25 years of experience doing SRE and DevOps
- More than a decade of that as an Observability Subject Matter Expert

I'm writing the book on being on-call. If you've ever experience the on-call
pager rotation from hell, I bet you're looking for the solution.

I've got it.

Look for the preview link in the description below.  I'd love to get your
feedback on the project!

- Today: Let's dig into what logs really are!

What's your biggest challenge with logs right now? Drop a comment below. I read
every one, and they help shape future videos.

## Syslog Format

If you are using a modern Mac you still have Syslog compatibility APIs on your
system.  Linux or BSD user?  You're still actively using a modern Syslog right
now!  So let's take a closer look at how Syslog messages are formatted.

What's made this format last 45 years?

There are three primary parts of a Syslog message:

1. Priority.  On the network this is a 3 digit decimal number inside angular
   brackets. `<NNN>`  This encoded the Facility (what part of the system
   generated the message) and the severity (what we know today as log levels).
   The upper 5 bits are the facility and the lower 3 bits are the severity.

   To me the severity is most interesting.  We still use these log levels in
   many places today.  Likely in the code you are actively writing right now!

   | Value | Severity      | Description                             |
   |-------|---------------|-----------------------------------------|
   | 0     | Emergency     | System is unusable                      |
   | 1     | Alert         | Action must be taken immediately        |
   | 2     | Critical      | Critical conditions                     |
   | 3     | Error         | Error conditions                        |
   | 4     | Warning       | Warning conditions                      |
   | 5     | Notice        | Normal but significant condition        |
   | 6     | Informational | Informational messages                  |
   | 7     | Debug         | Debug-level messages                    |

2. Header. Following the priority is the timestamp and hostname (or
   host ID).  A very simple format, but no year and no timezone.  Hmm!

   `Mmm dd hh:mm:ss hostname`

3. Finally the Message.  This was normally, but not always, formatted as a tag
   followed by square brackets containing the process ID.  The tag was usually
   the process name.  Following this was an arbitrary message.

   `sshd[1234]: Accepted publickey for jack`

The full message would look something like this example:

```
<38>Feb  7 14:23:09 webserver sshd[1234]: Accepted publickey for jack
```

## RFC 5424 and Evolution

RFC 5424 fixed the obvious timestamp issues while also adding support for
structured key / value pairs.  But this included a namespace standard as well
(kinda like LDAP), and was never widely adopted.  Folks were more likely to
put JSON into the Message field instead.  This was 2009 after all!

In hindsight, using the advanced features of RFC 5424 made using Syslog much
less simple and much more enterprise-y.

Still with me? Let's get practical.

## Logging Today

I bring in the history of logging because it is the oldest Observability
signal.  There is quite a bit of well thought out practices for dealing with,
pipelining, and analyzing logs.  Our goal is to always have better logging
practices than Syslog.  We stand on the shoulders of giants, and those are
large shoulders indeed.

As with metrics, logs are also a specific data type in the Observability
space. They are definitely the most flexible Observability signal too!  If you
haven't seen my "What are Metrics?" video, I'll put a link in the card above
and in the description.  But more on that in later videos.

Think of a log as a row in a database table.  Actually, a wide database table
with many columns that we'll call "fields."

Each log can have a large number of possible fields. But, use the same field
names consistently to make your database queries simple and efficient. If an
IP Address is a common field used in your applications, make sure its logged
with the same field name everywhere.  As an Observability Engineer, when I
pipeline logs to a centralized platform, I will also make sure to annotate the
logs with the Pod, Service, Namespace, and Kubernetes Cluster in a similar
standardized way.

The best thing about logs is that there is no limit in the value assigned to a
specific field.  This is different from Metrics in that this does not cause a
cardinality explosion.  So use unique identifiers, transaction IDs, usernames,
etc to make them fully descriptive of the event they describe.

## SEARCH

So how do we create effective logs in our applications? I've developed a
framework called the "SEARCH Method" that I cover in detail in another video.
I'll link that in the description. But let me give you the quick summary here,
because these are the fundamentals you need to know. Logs should be:

- S: **Structured (JSON)** and a flexible Schema
- E: Log **Errors** including stacktraces and error IDs
- A: Always **Audit** the Action (read/write/get/post/etc)
- R: What **Resources** and Users were affected 
- C: Log status **Codes**, and use log **Levels**
- H: Include a **Human** readable message field

## Log Levels

In fact, let's dig a little more into log levels and what each level should be
used for.  I'm going to use the common log levels used in Log4j.

- **TRACE:** When you need to trace logic through each function, method, database
  call, IO operation, etc.  Most likely, you want to use Observability Tracing
  or Profiling signals here instead, but this exists as well.
- **DEBUG:** Diagnostics helpful to more than just developers.  Think about
  on-call.  However, expect that this level may be filtered in production.
- **INFO:** A wide event for every API call or transaction.
- **WARN:** Any condition which might represent a future issue or that
  the application has self-recovered from without being visible to the user.
- **ERROR:** Any condition and stack trace that caused a user visible failure.

## Canonical Logs

Use the INFO level for Canonical or Wide events.  Ideally, every API call or
transaction should emit one log that is this Canonical log event.  I always
think about Apache or NGINX logs as a great example of what Canonical logs
are.  While they are not JSON, they are well structured and contain every
single detail about the request.

```
Apache Combined Log Format - Example Canonical Logs

192.168.1.105 - jack [07/Feb/2025:14:23:09 -0500] "GET /api/v1/users/12345 HTTP/1.1" 200 4523 "https://app.example.com/dashboard" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" request_time=0.234
10.42.1.18 - sarah [07/Feb/2025:14:23:11 -0500] "POST /api/v1/orders HTTP/1.1" 201 856 "https://shop.example.com/checkout" "Mozilla/5.0 (iPhone; CPU iPhone OS 17_2 like Mac OS X) AppleWebKit/605.1.15" request_time=0.145
172.16.0.89 - - [07/Feb/2025:14:23:15 -0500] "GET /api/v1/products/9876 HTTP/1.1" 404 312 "-" "axios/1.6.2" request_time=0.012
192.168.1.105 - mike [07/Feb/2025:14:23:18 -0500] "PUT /api/v1/users/12345/profile HTTP/1.1" 200 1891 "https://app.example.com/settings" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36" request_time=0.456
10.42.1.18 - admin [07/Feb/2025:14:23:22 -0500] "DELETE /api/v1/cache HTTP/1.1" 204 0 "https://admin.example.com/tools" "Mozilla/5.0 (X11; Linux x86_64; rv:122.0) Gecko/20100101 Firefox/122.0" request_time=0.089
```

However, you should use JSON.

## Downsides

The log data type does have downsides.  The most obvious is that they can be
incredibly voluminous. I've dealt with logging platforms handling hundreds of
terabytes of log data per day. This can make them very expensive to store and
slow to analyze.  Usually, I do not use logs for real time analysis or
alerting. Although, with modern stacks, this is easily possible today.

Unstructured logs are fragile to parse as subtle changes can break complex
regular expression matching patterns.  They also require more advanced tools
(also known as more expensive) to parse and analyze.  Not following best
practices on the application end, causes exponentially more expense on the
platform end.

## Platform Concerns

Cardinality wise, while a field name in a log message can have any value, the
number of fields or columns that can be realistically supported is limited.
You can only have so many columns in the database table before things become
inefficient. In OpenSearch or ElasticSearch I think the default limit is 1,000
fields. So, use a field schema!

Finally, watch out for SDKs that encode logs directly in the application and
stream or batch them in a binary format directly to a collector.  I'm looking
at you, OpenTelemetry! If the Observability pipeline is down and you have no
ability to debug the money making part of the business or even recover from it
-- that's a bad situation to be in.  Be careful of the blast radius that can
exist here.

## So, What Are Logs?

So, what are logs?

Logs are data.

Logs are rows in a database of transactions.

Logs are Canonical events.

Logs are structured JSON.

Logs are schematized.

Logs are the next generation of Syslog.

Logs are human readable.

## What's Next for Cardinality Cloud?

What's next for Cardinality Cloud?

I'm working on a book! I don't know how many teams I've worked with to pull
them out of an unsustainable on-call rotation.  Over the years I've built a
specific practice around how to dig out from 100s of pages per day.
Interested?  Check out the preview available on the Cardinality Cloud website.
Links are in the description below.  I'd love to hear what you think.  Better,
I'd love to include what's worked for you for a happy and healthy on-call
rotation.

If this helped clarify what logs really are, share it with your team. And
I'll see you in the next video.

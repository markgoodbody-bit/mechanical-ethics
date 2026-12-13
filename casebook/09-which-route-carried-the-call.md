# Which route carried the call?

Constructed case study · 13 December 2026

The engineer at the next desk has a good reason to think the service worked. A labelled test call reached the destination the service owner had agreed, before the deadline. The telephone group, H3, also recorded that it forwarded the call after the agreed number of rings. Both records bear the same call identifier. Can the engineer close the fault on H3?

There are two ways the caller can get through. H3 can forward the call, and a fallback can carry it when that route fails. In one history H3 delivers the call. In another, H3 selects an outgoing leg that goes nowhere and the fallback delivers a different leg of the same call. The destination can issue exactly the same receipt in both histories. The caller has had the benefit of the fallback. Keeping it available protects the next caller while the engineer checks H3.

## What the next engineer can say

> The agreed destination received our test in time. H3 selected an outgoing leg. I can confirm that H3 delivered this test when I can follow that leg, including any transfer, to the arrival.

A reviewer with access can check that connection and return the result they are authorised to share. The test identifier can stand in for a caller’s name. If the record stops at the transfer, the destination result still stands and the H3 question has an owner.

Friday’s report had silently omitted groups whose setting could not be read. Starting from the roster now gives Monday’s engineer an H3 entry marked *unknown* and the option to ask for a reading. To learn whether that correction reached a real decision, look for the engineer’s own dated work item showing which report they used, the fact they noticed and the action they chose. To establish that they acted before the first complaint, check when complaints actually reached each agreed intake route, including the weekend backlog. A caller who gave up quietly may have needed help earlier.

## Which count improved?

Suppose twelve test calls ran in each round. The caller’s question is whether the agreed destination received the call in time. The engineer also needs to know whether H3 carried it there. In the first round eight arrived in time, all through H3, and four missed. In the second, six are confirmed through H3, one through the fallback alone, one missed and four are unresolved.

| Evidence from the second round | Reached the destination in time | Reached it through H3 in time |
| --- | ---: | ---: |
| Four outcomes still open | 7–11 of 12 | 6–10 of 12 |
| Two of those four verified as fallback-only arrivals | 9–11 of 12 | 6–8 of 12 |

Even if the last two both missed, more test calls got through than in the first round. Even if both went through H3, that route could only equal its earlier eight. The service owner can keep the fallback in service and the engineer can keep the H3 fault under investigation. Either claim can be revised when the missing records arrive.

All groups, calls and results in this case are synthetic. The companion gives the two possible histories and a runnable check. [TRACE example](https://github.com/markgoodbody-bit/TRACE/blob/main/examples/call-routing/README.md) · [ME chapter 9 on the next visitor](https://github.com/markgoodbody-bit/mechanical-ethics/blob/fc64148df7a06d777f9e5b28ea83ae6b8dabfe38/working-editions/v1.2.7/ME-1.2.7.md#what-changed-for-the-next-visitor)

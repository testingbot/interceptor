# TEMPORARY testingbot fork: switch back to pion/interceptor

This branch is pion/interceptor **v0.1.53** plus one upstream pull request
that is not merged yet: **pion/interceptor#516** (GCC's FeedbackAdapter
remembers the packets sent in the last 5 s instead of the last 250, so the
estimator still hears TWCC feedback when more than 250 packets are in flight).

testingbot/webrtc-ios-v2 (iosstream) uses it through a `replace` directive in
its go.mod, tag `v0.1.53-testingbot.1`. Nothing else is changed here and
nothing else should be: no testingbot features, only upstream fixes we are
waiting for.

Switch back as soon as pion releases a version that contains #516 (or an
equivalent fix): drop the `replace` in webrtc-ios-v2's go.mod, bump
`github.com/pion/interceptor` to that release, rerun `harness/link` there, and
archive this fork.

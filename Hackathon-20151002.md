This [session](https://www.monitoring-plugins.org/archive/devel/2015-September/010059.html) starts on [Friday, 2nd Oct 2015, 10 o'clock  CEST](http://www.timeanddate.com/worldclock/fixedtime.html?msg=Monitoring+Plugins+Bug+Squashing+Sprint&iso=20151002T10&p1=2826). Join us at the [IRC](http://en.wikipedia.org/wiki/Internet_Relay_Chat) channel `#monitoring-plugins` on the [Freenode](https://freenode.net/) network.

The primary focus is actual reviewing and integrating:

* [Fixing issues targeted for 2.1.2 AND tagged 'squash'](https://github.com/monitoring-plugins/monitoring-plugins/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Asquash+milestone%3A2.1.2)
* [Fixing issues targeted for 2.1.2](https://github.com/monitoring-plugins/monitoring-plugins/milestones/2.1.2)
* [Fixing issues targeted for 2.2 AND tagged 'squash'](https://github.com/monitoring-plugins/monitoring-plugins/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Asquash+milestone%3A2.2)
* [Issues tagged 'squash'](https://github.com/monitoring-plugins/monitoring-plugins/labels/squash)
* [Fixing issues targeted to next major version 2.2](https://github.com/monitoring-plugins/monitoring-plugins/milestones/2.2)
* [pending Pull Requests](https://github.com/monitoring-plugins/monitoring-plugins/pulls)


Done so far:

* Fixed (http) tests on [travis CI](https://travis-ci.org/monitoring-plugins/monitoring-plugins)
* Syntax check of perl plugins when running ['make test', even on travis CI] (https://github.com/monitoring-plugins/monitoring-plugins/compare/1861e6a2d911e3adf250e3c33720b8f56d0abbdf...20d223119eb40bd1ecdd637eb845f5e16c87bd36)
* PRs: [#1343](https://github.com/monitoring-plugins/monitoring-plugins/pull/1343), [#1345](https://github.com/monitoring-plugins/monitoring-plugins/pull/1345), [#1173](https://github.com/monitoring-plugins/monitoring-plugins/pull/1173), [#1330] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1330), [#1360](https://github.com/monitoring-plugins/monitoring-plugins/pull/1360), [#1349](https://github.com/monitoring-plugins/monitoring-plugins/pull/1349), [#1315](https://github.com/monitoring-plugins/monitoring-plugins/pull/1315), [#1336] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1336), [#1257] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1257), [#1325] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1325), [#1362] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1362), [#1361] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1361), [#1364] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1364), [#1363] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1363), [#1373] (https://github.com/monitoring-plugins/monitoring-plugins/pull/1373)
* Issues: [#1029](https://github.com/monitoring-plugins/monitoring-plugins/issues/1029), [#1062](https://github.com/monitoring-plugins/monitoring-plugins/issues/1062), [#1354](https://github.com/monitoring-plugins/monitoring-plugins/issues/1354), [#1359](https://github.com/monitoring-plugins/monitoring-plugins/issues/1359), [#1338](https://github.com/monitoring-plugins/monitoring-plugins/issues/1338)
* Proposal [PR #1363](https://github.com/monitoring-plugins/monitoring-plugins/pull/1363) to use exit code 3 for version and help
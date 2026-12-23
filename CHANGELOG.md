# Changelog

All notable changes to this project will be documented in this file.

## v0.12.0 - 2026-12-23

### Highlights

* Raise the `pybgpkit-parser` requirement to `>=0.26.0`, which builds on `bgpkit-parser` v0.26.0 (RFC conformance validation warnings, zero-length attribute and attribute flag validation, RFC 10093 NHC, RFC 9687 Send Hold Timer, RFC 10085 FlowSpec redirects, and the corrected RFC 8955 FlowSpec encodings). No Python API change.

## v0.11.0 - 2026-11-30

### Highlights

* Raise the `pybgpkit-parser` requirement to `>=0.25.0`, which builds on `bgpkit-parser` v0.25.0.
  The 0.25 line replaces the record-framing core: a full-table element count on an rrc00 RIB drops
  from 39.8 s to 2.3 s, and a filtered scan no longer decodes the attributes of records it cannot
  match. Parsed files also gain BMP version 4 and BMP ADD-PATH support and the element attribute
  fixes, with no Python API change.

## v0.10.0 - 2026-11-06

### Highlights

* Raise the `pybgpkit-parser` requirement to `>=0.24.0`, which builds on `bgpkit-parser` v0.24.0. Parsed update files now report the withdrawals the older parser dropped from messages whose withdrawn list starts with a default route, so per-file element counts can be higher than with v0.9.0.

## v0.9.0 - 2026-10-07

### Highlights

* Fix `Broker.latest()`, `Broker.peers()`, and `Broker.collectors()` against the current v3 API: latest items parse their per-item `delay`, peer and collector items match the v3 response shapes, and pagination no longer loops on endpoints that ignore page parameters ([#13](https://github.com/bgpkit/pybgpkit/pull/13)).
* Fix the remaining clients: `AsnLookup` parses the nested v3 items and starts at the 0-indexed `page`, `CommunityLookup` flattens the per-ASN community lists and reads the `sources` key, and `Roas` targets the v3 endpoint and paginates ([#13](https://github.com/bgpkit/pybgpkit/pull/13)).
* Add `BGPKITApiError` for all request failures and shared helpers in `bgpkit/_utils.py`; `Broker` honors the `BGPKIT_BROKER_URL` environment variable ([#13](https://github.com/bgpkit/pybgpkit/pull/13)).
* Add unit tests for every client and a `Tests` workflow that runs them on push and pull requests; `PeerItem`, `CollectorItem`, and `AsnInfo` field sets now match the v3 API responses ([#13](https://github.com/bgpkit/pybgpkit/pull/13)).

## v0.8.0 - 2026-07-02

### Highlights

* Update `pybgpkit-parser` dependency to `>=0.18.0`.

## v0.7.0 - 2026-06-09

### Highlights

* Update `pybgpkit-parser` dependency to `>=0.7.0`.
* Add `RouteParser`, `RouteElem`, and `Filter` re-exports from `pybgpkit-parser`.
* Modernize packaging to PEP 621 `pyproject.toml`.
* Fix Broker default API URL (`api.bgpkit.com/broker` → `api.bgpkit.com/v3/broker`).
* Add Broker `latest()`, `peers()`, and `collectors()` methods.
* Add `IpLookup` for IP address lookup (v3/utils/ip).
* Add `AsnLookup` for ASN information lookup (v3/utils/asn).
* Add `CommunityLookup` for BGP community queries and source listing.
* Remove unused `dataclasses_json` dependency.
* Add automated PyPI publishing via GitHub Actions and Trusted Publishing.
* Move tests into `tests/` directory.

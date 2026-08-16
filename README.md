# RTDM Service Adapter

Historical Java/JAX-RS adapter that exposes a JSON REST interface for invoking SAS Real-Time Decision Manager custom events.

The request model describes the RTDM host, port, event, identifier, timezone, input variables, and expected output variables. The adapter maps those values to the legacy SAS decision-service client library and returns a structured response.

## Historical deployment

The source was designed as a Java EE 6 web application using Jersey. It requires proprietary SAS client libraries and a compatible application server; those dependencies are not included.

## Security warning

The client supplies the target host and port, and the included cross-origin filter is permissive. Do not deploy the adapter as written. A modern replacement should fix the upstream destination, authenticate callers, validate all parameters, restrict CORS, and use encrypted transport.

## Status

Unmaintained compatibility bridge from 2015 for product versions that predated a suitable native REST API.

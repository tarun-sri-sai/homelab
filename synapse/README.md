# Synapse

## Examples

### homeserver.yaml

- The basic `homeserver.yaml` is generated using `synapse generate`.
- The final `homeserver.yaml` should look like below:

  ```yaml
    # Configuration file for Synapse.
    #
    # This is a YAML file: see [1] for a quick introduction. Note in particular
    # that *indentation is important*: all the elements of a list or dictionary
    # should have the same indentation.
    #
    # [1] https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html
    #
    # For more information on how to configure Synapse, including a complete accounting of
    # each option, go to docs/usage/configuration/config_documentation.md or
    # https://element-hq.github.io/synapse/latest/usage/configuration/config_documentation.html
    server_name: "matrix.myserver.local"
    pid_file: /data/homeserver.pid
    listeners:
    - port: 8008
        resources:
        - compress: false
        names:
        - client
        - federation
        tls: false
        type: http
        x_forwarded: true
    database:
    name: psycopg2
    args:
        user: synapse
        password: YOUR_POSTGRES_PASSWORD
        dbname: synapse
        host: postgres
        cp_min: 5
        cp_max: 10
    log_config: "/data/matrix.myserver.local.log.config"
    media_store_path: /data/media_store
    registration_shared_secret: "AUTO_GENERATED_SHARED_SECRET"
    report_stats: false
    macaroon_secret_key: "AUTO_GENERATED_SECRET_KEY"
    form_secret: "AUTO_GENERATED_FORM_SECRET"
    signing_key_path: "/data/matrix.myserver.local.signing.key"
    trusted_key_servers:
    - server_name: "matrix.org"

    experimental_features:
    # MSC3266: Room summary API. Used for knocking over federation
    msc3266_enabled: true
    # MSC4143: MatrixRTC. For historical reasons this flag enables the transports
    # endpoint defined in MSC4519.
    msc4143_enabled: true
    # MSC4222 needed for syncv2 state_after. This allow clients to
    # correctly track the state of the room.
    msc4222_enabled: true
    msc4502_enabled: true
    msc4512_enabled: true

    # The maximum allowed duration by which sent events can be delayed, as
    # per MSC4140.
    max_event_delay_duration: 24h

    rc_message:
    # This needs to match at least e2ee key sharing frequency plus a bit of headroom
    # Note key sharing events are bursty
    per_second: 0.5
    burst_count: 30

    rc_delayed_event_mgmt:
    # This needs to match at least the heart-beat frequency plus a bit of headroom
    # Currently the heart-beat is every 5 seconds which translates into a rate of 0.2Hz
    per_second: 1
    burst_count: 20

    matrix_rtc:
    transports:
        # The transport you specify will be made available to clients over the
        # /_matrix/client/unstable/org.matrix.msc4143/rtc/transports endpoint as
        # defined in MSC4519.
        - type: livekit
        # Replace this with the actual URL of your MatrixRTC Authorization Service
        livekit_service_url: https://matrix-rtc.myserver.local/livekit/jwt

    app_service_config_files:
    - /etc/matrix-rtc/livekit-registration.yaml

    # vim:ft=yaml
  ```

# Install Frigate

## Create the Frigate Directory Structure

```bash
mkdir -p ~/frigate/config
mkdir -p ~/frigate/media/frigate
cd ~/frigate
```

Verify:

```bash
tree ~/frigate
```

Expected:

```text
frigate
├── config
└── media
    └── frigate
```

## Create the Frigate Configuration File

```bash
nano ~/frigate/config/config.yml
```

Paste:

```yaml
mqtt:
  enabled: false

go2rtc:
  streams:
    moveit1_main:
      - rtsp://USERNAME:PASSWORD@192.168.1.30:554/h264Preview_01_main
    moveit1_sub:
      - rtsp://USERNAME:PASSWORD@192.168.1.30:554/h264Preview_01_sub

    round1_main:
      - rtsp://USERNAME:PASSWORD@192.168.1.31:554/h264Preview_01_main
    round1_sub:
      - rtsp://USERNAME:PASSWORD@192.168.1.31:554/h264Preview_01_sub

    round2_main:
      - rtsp://USERNAME:PASSWORD@192.168.1.32:554/h264Preview_01_main
    round2_sub:
      - rtsp://USERNAME:PASSWORD@192.168.1.32:554/h264Preview_01_sub

ffmpeg:
  input_args: preset-rtsp-generic

detectors:
  cpu1:
    type: cpu
    num_threads: 3

objects:
  track:
    - person
    - dog
    - cat

cameras:
  moveit1:
    enabled: true

    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/moveit1_main
          roles:
            - record

        - path: rtsp://127.0.0.1:8554/moveit1_sub
          roles:
            - detect

    detect:
      fps: 5

  round1:
    enabled: true

    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/round1_main
          roles:
            - record

        - path: rtsp://127.0.0.1:8554/round1_sub
          roles:
            - detect

    detect:
      fps: 5

  round2:
    enabled: true

    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/round2_main
          roles:
            - record

        - path: rtsp://127.0.0.1:8554/round2_sub
          roles:
            - detect

    detect:
      fps: 5

record:
  enabled: true

  alerts:
    retain:
      days: 4

      mode: all
  detections:
    retain:
      days: 4

      mode: all
  continuous:
    days: 2
  motion:
    days: 4
  preview:
    quality: high
snapshots:
  enabled: true

  retain:
    default: 4

  timestamp: true
  bounding_box: false
  quality: 71
review:
  alerts:
    labels:
      - person
      - dog
      - cat

  detections:
    labels:
      - cat
      - dog
      - person
  genai:
    enabled: true
    detections: true
    image_source: recordings
live:
  quality: 25

version: 0.18-0
detect:
  enabled: true
```

Save and exit.

## Create the Docker Compose File

```bash
nano ~/frigate/docker-compose.yml
```

Paste:

```yaml
services:
  frigate:
    container_name: frigate
    privileged: true
    restart: unless-stopped
    image: ghcr.io/blakeblackshear/frigate:stable
    shm_size: "2gb"

    volumes:
      - ./config:/config
      - /srv/storage/frigate:/media/frigate
      - /etc/localtime:/etc/localtime:ro

    tmpfs:
      - /tmp/cache:size=1000M

    ports:
      - "5000:5000"      # Web UI
      - "8554:8554"      # RTSP feeds
      - "8555:8555/tcp"  # WebRTC
      - "8555:8555/udp"  # WebRTC
    environment:
      - FRIGATE_RTSP_PASSWORD=PASSWORD
```

Save and exit.

## Download the Frigate Container

```bash
docker compose pull
```

## Start Frigate

```bash
docker compose up -d
```

## Verify the Container Is Running

```bash
docker ps
```

Expected output should show:

```text
frigate
```

## View Frigate Logs

```bash
docker compose logs -f
```

Press:

```text
Ctrl+C
```

to stop viewing logs.

## Open the Frigate Web Interface

Open:

```text
http://SERVER-IP:5000
```

Example:

```text
http://192.168.1.100:5000
```

Find your server IP:

```bash
ip addr show
```
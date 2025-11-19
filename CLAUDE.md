# CLAUDE.md

This file provides guidance for AI assistants working with the telemetry-injector codebase.

## Project Overview

**telemetry-injector** is a Python tool that creates videos with embedded CAMM (Camera Motion Metadata) or GPMD (GoPro Metadata) telemetry from geotagged photos. This enables uploading to Google Street View API and sharing videos with embedded GPS data.

**Organization:** Trek View
**License:** MIT

### Core Workflow

1. Takes geotagged images as input
2. Extracts GPS telemetry and parses into GPX format
3. Creates CAMM/GPMD binary data from GPX
4. Creates MP4 video from photos using ffmpeg
5. Injects telemetry stream into the video file

## Directory Structure

```
telemetry-injector/
├── telemetry-injector.py    # Main entry point and CLI
├── metadata/                 # Core metadata processing
│   ├── metadata.py          # Video creation and metadata writing
│   ├── camm.py              # CAMM format (Google Street View)
│   ├── gpmd.py              # GPMD format (GoPro)
│   ├── gpmd_klvs.py         # KLV data packing for GPMD
│   └── mp4.py               # MP4 atom/box manipulation
├── spatialmedia/            # Spatial media utilities (Google)
│   ├── metadata_utils.py    # Spherical metadata injection
│   ├── mpeg/                # MPEG4 container handling
│   └── gui.py               # GUI interface (not primary)
├── tests/                   # Test files
│   ├── test_ffmpeg_image_pattern.py
│   └── gpx/                 # Test GPX files
└── requirements.txt         # Python dependencies
```

## Development Setup

### Prerequisites

- Python 3.x
- ffmpeg (for video creation)
- exiftool (for image metadata extraction)

### Installation

```shell
# Clone and setup virtual environment
git clone https://github.com/trek-view/telemetry-injector
cd telemetry-injector
python3 -m venv telemetry-injector_venv
source telemetry-injector_venv/bin/activate

# Install dependencies
pip3 install -r requirements.txt
```

### Dependencies

- `gpxpy==1.4.2` - GPX file parsing
- `geographiclib==2.0` - Geodesic calculations
- `haversine==2.7.0` - Distance calculations
- `pytest==7.2.0` - Testing

## Commands

### Running the Tool

**From images (primary use case):**
```shell
# CAMM metadata injection
python3 telemetry-injector.py -c -i INPUT_IMAGE_DIRECTORY/ -o OUTPUT_VIDEO_FILE.mp4

# GPMD metadata injection
python3 telemetry-injector.py -g -i INPUT_IMAGE_DIRECTORY/ -o OUTPUT_VIDEO_FILE.mp4
```

**From existing video + GPX:**
```shell
# CAMM metadata injection
python3 telemetry-injector.py -c -v input_video.mp4 -x input.gpx -o output.mp4

# GPMD metadata injection
python3 telemetry-injector.py -g -v input_video.mp4 -x input.gpx -o output.mp4
```

### CLI Arguments

- `-c, --inject-camm-metadata` - Use CAMM format
- `-g, --inject-gpmd-metadata` - Use GPMD format
- `-i, --images-directory` - Input image directory
- `-v, --video` - Input MP4 video file
- `-x, --gpx` - Input GPX file
- `-o, --output` - Output MP4 file

### Testing

```shell
pytest
```

## Architecture

### Key Modules

#### `telemetry-injector.py`
Main CLI entry point. Handles argument parsing and routes to appropriate metadata injection functions.

#### `metadata/metadata.py`
Core orchestration module:
- `create_video_from_images()` - Main function for image-to-video conversion
- `write_metadata()` - Injects metadata into existing video
- `ffmpeg_video_from_images()` - Calls ffmpeg for video creation
- `get_images_metadata()` - Uses exiftool to extract GPS data

#### `metadata/camm.py`
Implements CAMM (Camera Motion Metadata) specification:
- `CammMetadataCase0-7` - Different CAMM data packet types
- Case 6 is the primary GPS data packet containing lat/lon/alt/velocity
- `get_gpx_data()` - Converts GPX to CAMM binary format

#### `metadata/gpmd.py`
Implements GPMD (GoPro Metadata) specification:
- `Gpmf` class - GoPro metadata container
- `get_gpx_data()` - Converts GPX to GPMD binary format
- Creates nested KLV (Key-Length-Value) structures

#### `metadata/mp4.py`
MP4 container manipulation:
- Various Box classes (StsdBox, SttsBox, StcoBox, etc.)
- `Mp4Atom` - Main class for reading/writing MP4 structure
- `create_camm_metadata_atoms()` / `create_gpmd_metadata_atoms()` - Creates new trak atoms

#### `spatialmedia/metadata_utils.py`
From Google's spatial media toolkit:
- Injects spherical metadata for 360 video compatibility
- Handles UUID boxes for spherical XML metadata

### Data Flow

1. **Image Processing**: exiftool extracts GPS metadata from images
2. **GPX Generation**: GPS points converted to GPX format with extensions
3. **Binary Conversion**: GPX converted to CAMM/GPMD binary packets
4. **Video Creation**: ffmpeg creates MP4 from image sequence
5. **Metadata Injection**: New trak atom added to MP4 with telemetry data
6. **Spherical Metadata**: Optional spherical metadata injected

## Code Conventions

### Style Guidelines

- Python 3 compatible code
- Uses `struct` for binary data packing (big-endian `>` format)
- Classes follow MP4 box/atom naming conventions
- GPX extensions used for velocity and accuracy data

### MP4 Structure

The code works with MP4 container format:
- **ftyp** - File type
- **mdat** - Media data (video frames + telemetry)
- **moov** - Movie metadata
  - **trak** - Track containers (video, audio, metadata)
    - **tkhd** - Track header
    - **mdia** - Media information
      - **mdhd** - Media header
      - **hdlr** - Handler reference
      - **minf** - Media information container
        - **stbl** - Sample table

### Binary Data Formats

**CAMM packets**: Little-endian (`<`), 4-byte header + payload
**GPMD packets**: Big-endian (`>`), KLV nested structure
**MP4 atoms**: Big-endian (`>`), size + fourcc + data

### Important Constants

- Framerate: 5 fps (default)
- CAMM timescale: 90000
- GPMD timescale: 1000

## Common Tasks

### Adding a New Metadata Format

1. Create new module in `metadata/` following `camm.py` pattern
2. Implement `get_gpx_data()` function returning `{'metadata': [...], 'duration': float, 'start_time': datetime}`
3. Add `create_*_metadata_atoms()` method to `Mp4Atom` class
4. Update `telemetry-injector.py` CLI handling

### Modifying Video Creation

Video creation uses ffmpeg subprocess in `metadata.py`:
- `ffmpeg_video_from_images()` - Modify ffmpeg parameters here
- Image pattern detection in `get_ff_names()`

### Working with MP4 Atoms

When modifying MP4 structure:
1. Use existing Box classes in `metadata/mp4.py`
2. Implement `create()`, `load()`, `save()`, and `size()` methods
3. Call `resize()` on parent containers after modifications

## Testing

### Running Tests

```shell
pytest tests/
```

### Test Coverage

Current tests cover:
- `test_ffmpeg_image_pattern.py` - Image filename pattern detection

### Test Data

GPX test files in `tests/gpx/` directory.

## Troubleshooting

### Common Issues

1. **"Atleast 10 images are required"** - Minimum 10 images needed for video creation
2. **"Image file name has no proper sequence"** - Images must be numbered sequentially (e.g., `001.jpg`, `002.jpg`)
3. **ffmpeg not found** - Ensure ffmpeg is installed and in PATH
4. **exiftool not found** - Ensure exiftool is installed and in PATH

### Debug Output

The tool prints MP4 structure and metadata positions during processing. Look for:
- `mdat_size` - Media data size
- `m_pos` - Metadata position offsets
- Structure printout from `mp4_st.print_structure()`

## External Resources

- [CAMM Specification](https://developers.google.com/streetview/publish/camm-spec)
- [GoPro GPMF Specification](https://github.com/gopro/gpmf-parser)
- [Google Spatial Media](https://github.com/google/spatial-media)
- [Trek View Blog - CAMM](https://www.trekview.org/blog/2021/metadata-exif-xmp-360-video-files-camm-camera-motion-metadata-spec/)
- [Trek View Blog - GPMD](https://www.trekview.org/blog/2020/metadata-exif-xmp-360-video-files-gopro-gpmd/)

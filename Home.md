Welcome to the ffmpeg_libyami wiki!

Overview
--------

ffmpeg-libyami consists in a collection of libyami based decoder/encoder/yamivpp for
ffmpeg.

  * `libyami_h264' decoder is used to decode H.264 AVC video to VA surfaces, depending
    on the underlying hardware capabilities. This decoder is also able
    to download the decoded surface to raw YUV buffers(AVFrame) if don't used the pipeline mode.

  * `libyami_hevc' decoder is used to decode HEVC(h265) video to VA surfaces, depending
    on the underlying hardware capabilities. This decoder is also able
    to download the decoded surface to raw YUV buffers(AVFrame) if don't used the pipeline mode.

  * `libyami_vp8' decoder is used to decode vp8 video to VA surfaces, depending
    on the underlying hardware capabilities. This decoder is also able
    to download the decoded surface to raw YUV buffers(AVFrame) if don't used the pipeline mode.

  * `libyami_h264' encoder is used to encode into H.264 AVC videos. By default, raw format bitstreams
    are generated. In the pipeline mode, it's will used VA surfaces as input.

  * `libyami_vp8' encoder is used to encode into vp8 videos. By default, raw format bitstreams
    are generated. In the pipeline mode, it's will used VA surfaces as input.

  * `yamivpp' is used to filter VA surfaces, for e.g. scaling, This filter is also used to upload raw
    YUV pixels into VA surfaces.


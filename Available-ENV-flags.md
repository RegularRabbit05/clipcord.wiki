

    BOT_TOKENS // separated by commas
    BOT_CHANNEL // channel where the clips are sent
    BOT_WORD // trigger message the user sends in chat to clip the voice chat
    BOT_CLIP_LEN // total duration of clip
    BOT_THR_LEN // trigger duration (how long should they be screaming)
    BOT_AFT_LEN // after the trigger how long should you clip more (before trigger = total len - after leb)
    BOT_MAX_VOLUME // average volume to trigger the clipping over the span of THR seconds
    BOT_MODEL_DIR // Directory from which the bot will fetch voice recognition model (don't set to disable voice recognition, set to "." for working directory)
    BOT_SOUNDBOARD // Id of the soundboard you'd like to play when it starts clipping


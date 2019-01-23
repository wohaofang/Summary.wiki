```
<audio :src="url"  @timeupdate="getCurrentTime" @canplaythrough="getTimes" controls="controls" ref="audio" ></audio>


  methods: {
    getTimes() { // 音频总时长
      console.log(this.$refs.audio.duration);
    },
    getCurrentTime(){ // 当前播放时间
       console.log(this.$refs.audio.currentTime);
    }
  },

```
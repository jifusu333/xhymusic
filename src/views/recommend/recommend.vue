<template>
  <div>
    <!--    banner-->
    <el-carousel :interval="5000" type="card" height="180px">
      <el-carousel-item v-for="(item, index) in banners" :key="index">
        <img class="banner" :src="item.imageUrl" :alt="item.typeTitle">
      </el-carousel-item>
    </el-carousel>
    <!--    每日推荐音乐-->
    <div class="container">
      <div class="hotFirst daily-title">
        <i class="el-icon-date"></i> 每日推荐音乐
        <span class="daily-tip">每日0点更新</span>
      </div>
      <div class="daily-section">
        <transition-group name="fade" tag="div" class="grid-2 daily-grid">
          <template v-for="(item, index) in dailyRecommendSongs">
            <div :key="item.id" class="daily-song-item" @click="playDailySong(item, index)">
              <div class="song-cover">
                <img :src="getCoverUrl(item)" alt="">
                <div class="play-overlay">
                  <i class="el-icon-video-play"></i>
                </div>
              </div>
              <div class="song-info">
                <div class="song-name">{{item.name}}</div>
                <div class="song-artist">
                  <template v-for="(artist, i) in getArtists(item)">
                    <span :key="i">{{artist.name}}</span>
                    <span :key="'sep-' + i" v-if="i < getArtists(item).length - 1"> / </span>
                  </template>
                </div>
              </div>
              <div class="collect-btn" @click.stop="collectSong(item)">
                <i v-if="collectedSongs[item.id]" class="el-icon-star-on"></i>
                <i v-else class="el-icon-star-off"></i>
              </div>
            </div>
          </template>
        </transition-group>
      </div>

      <!--    推荐歌单-->
      <div class="hotFirst">
        <i class="el-icon-collection"></i> 推荐歌单
        <span class="refresh-btn" @click="refreshPlaylists"><i class="el-icon-refresh"></i> 换一批</span>
      </div>
      <div class="grid-5">
        <transition-group name="fade" tag="div">
          <template v-for="item in randomPlaylists">
            <div @click="songlist(item.id)" :key="item.id" class="playlist-item">
              <song-outline>
                <template v-slot:img>
                  <img :src="item.picUrl" alt="">
                </template>
                <template v-slot:creator>
                  <span><i class="el-icon-caret-right"></i>{{count(item.playCount)}}</span>
                </template>
                <template v-slot:sentence>
                  <div>{{item.name}}</div>
                </template>
              </song-outline>
            </div>
          </template>
        </transition-group>
      </div>

      <div class="hot">独家放送<i class="el-icon-arrow-right"></i></div>
      <div class="grid-4">
        <template v-for="item in exclusive">
          <div :key="item.id" @click="goMv(item.id, item.type)">
            <song-outline>
              <template v-slot:img>
                <img :src="item.sPicUrl" alt="">
              </template>
              <template v-slot:creator>
                <span>{{item.copywriter}}</span>
              </template>
              <template v-slot:sentence>
                <div>{{item.copywriter}}</div>
              </template>
            </song-outline>
          </div>
        </template>
      </div>
      <div class="hot" @click="goLatest">最新音乐<i class="el-icon-arrow-right"></i></div>
      <div class="grid-2 latest">
        <template v-for="(item, index) in latestMusic">
          <div :key="item.id">
            <music-outline :music="item" :index="index"></music-outline>
          </div>
        </template>
      </div>
      <div class="hot">推荐MV<i class="el-icon-arrow-right"></i></div>
      <div class="grid-4">
        <template v-for="item in mvs">
          <div :key="item.id" @click="goMv(item.id, item.type)">
            <song-outline>
              <template v-slot:img>
                <img :src="item.picUrl" alt="">
              </template>
              <template v-slot:creator>
                <span>{{item.copywriter}}</span>
              </template>
              <template v-slot:sentence>
                <div>{{item.name}}</div>
              </template>
            </song-outline>
          </div>
        </template>
      </div>
    </div>
  </div>
</template>

<script>
import musicOutline from '../../components/songOutline /musicOutline'
import songOutline from '../../components/songOutline /songOutline'
export default {
  name: 'recommend',
  components: {
    songOutline,
    musicOutline
  },
  data () {
    return {
      // banner数据
      banners: {},
      // 网友精选碟
      toplist: [],
      latestMusic: [],
      mvs: [],
      exclusive: [],
      // 每日推荐音乐
      dailyRecommendSongs: [],
      // 随机推荐歌单
      randomPlaylists: [],
      // 已收藏的歌曲
      collectedSongs: {},
      // 刷新状态
      isRefreshing: false
    }
  },
  created () {
    // 处理请求
    this.getBanner()
    this.getTop()
    this.getDailyRecommend()
    this.getLatestMusic()
    this.getMv()
    this.getExclusive()
    this.getCollectedSongs()
    this.$store.commit('editActiveName', 'recommend')
  },
  methods: {
    // 获取banner数据
    getBanner () {
      this.$http.get('/banner').then(data => {
        this.banners = data.banners
      })
    },
    // 获取热门歌单
    getTop () {
      this.$http.get('/personalized?limit=30').then(data => {
        this.toplist = data.result
        this.randomPlaylists = this.shuffleArray(this.toplist).slice(0, 10)
      })
    },
    // 获取每日推荐音乐
    getDailyRecommend () {
      const today = new Date().toDateString()
      const storedDate = window.localStorage.getItem('dailyRecommendDate')
      const storedSongs = window.localStorage.getItem('dailyRecommendSongs')

      if (storedDate === today && storedSongs) {
        this.dailyRecommendSongs = JSON.parse(storedSongs)
        return
      }

      this.$http.get('/personalized/newsong?limit=20').then(data => {
        let songs = data.result.map(item => item.song)
        songs = this.shuffleArray(songs).slice(0, 6)
        this.dailyRecommendSongs = songs
        window.localStorage.setItem('dailyRecommendDate', today)
        window.localStorage.setItem('dailyRecommendSongs', JSON.stringify(songs))
      }).catch(() => {
        this.$http.get('/top/song?limit=20').then(data => {
          let songs = data.data
          songs = this.shuffleArray(songs).slice(0, 6)
          this.dailyRecommendSongs = songs
          window.localStorage.setItem('dailyRecommendDate', today)
          window.localStorage.setItem('dailyRecommendSongs', JSON.stringify(songs))
        })
      })
    },
    // 数组随机排序
    shuffleArray (array) {
      const newArray = [...array]
      for (let i = newArray.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1))
        ;[newArray[i], newArray[j]] = [newArray[j], newArray[i]]
      }
      return newArray
    },
    // 获取歌曲封面URL（兼容不同数据格式）
    getCoverUrl (song) {
      if (song.al && song.al.picUrl) {
        return song.al.picUrl
      }
      if (song.album && song.album.picUrl) {
        return song.album.picUrl
      }
      return ''
    },
    // 获取歌手数组（兼容不同数据格式）
    getArtists (song) {
      if (song.ar && song.ar.length > 0) {
        return song.ar
      }
      if (song.artists && song.artists.length > 0) {
        return song.artists
      }
      return []
    },
    // 刷新推荐歌单
    refreshPlaylists () {
      if (this.isRefreshing) return
      this.isRefreshing = true
      this.randomPlaylists = []
      setTimeout(() => {
        this.randomPlaylists = this.shuffleArray(this.toplist).slice(0, 10)
        this.isRefreshing = false
      }, 500)
    },
    // 播放每日推荐歌曲
    playDailySong (song, index) {
      const songs = this.dailyRecommendSongs
      this.$store.commit('getTotal', songs.length)
      this.$store.commit('getSongs', songs)
      this.$store.dispatch('play', { num: index, name: 'songTable' })
    },
    // 收藏/取消收藏歌曲
    collectSong (song) {
      if (this.accountId === null) {
        this.$message.error('请先登录')
        return
      }

      const isCollected = this.collectedSongs[song.id]
      const op = isCollected ? 'del' : 'add'

      this.$http.get(`/playlist/tracks?op=${op}&pid=${this.songMenuId}&tracks=${song.id}`).then(data => {
        if (data.code === 200) {
          if (op === 'add') {
            this.$message.success('成功收藏该歌曲')
            this.$set(this.collectedSongs, song.id, song.id)
          } else {
            this.$message.warning('您取消收藏该歌曲')
            this.$delete(this.collectedSongs, song.id)
          }
        }
      }).catch(() => {
        this.$message.error('操作失败，请稍后重试')
      })
    },
    // 获取已收藏的歌曲
    getCollectedSongs () {
      if (this.accountId === null || this.songMenuId === null) return

      this.$http.get(`/playlist/detail?id=${this.songMenuId}`).then(data => {
        this.collectedSongs = {}
        for (const key of data.playlist.tracks) {
          this.$set(this.collectedSongs, key.id, key.id)
        }
      })
    },
    // 获取最新音乐
    getLatestMusic () {
      this.$http.get('/top/song?limit=10').then(data => {
        this.latestMusic = data.data.splice(0, 10)
      })
    },
    // 获取推荐mv
    getMv () {
      this.$http.get('/personalized/mv').then(data => {
        this.mvs = data.result
      })
    },
    // 获取独家放送
    getExclusive () {
      this.$http.get('/personalized/privatecontent').then(data => {
        this.exclusive = data.result
      })
    },
    // 去往歌单详情页
    songlist (id) {
      this.$store.commit('editActiveName', 'songMenu')
      this.$router.push({ path: '/songMenuDetail', query: { id } })
    },
    goLatest () {
      this.$router.push({
        path: '/latest'
      })
    },
    // 根据热门分类，去往对应歌单分类
    goSongMenu (name) {
      this.$router.push({
        path: '/songMenu',
        query: {
          name: name
        }
      })
    },
    count (number) {
      if (number / 10000 > 1) {
        return `${(Math.floor(number / 10000))}万`
      } else {
        return number
      }
    },
    goMv (id, type) {
      if (type === 1) {
        this.$router.push({
          path: '/videos',
          query: {
            id,
            type
          }
        })
      } else {
        this.$router.push({
          path: '/mv',
          query: {
            id,
            type
          }
        })
      }
    }
  },
  computed: {
    accountId () {
      return this.$store.state.accountId
    },
    songMenuId () {
      return this.$store.state.songMenuId
    }
  }
}
</script>

<style lang="stylus" scoped>
  .container
    margin 0 -20px
  .hotFirst
    margin 0 0 10px 20px
    cursor pointer
    font-size 18px
    font-weight bold
    position relative
    i
      margin-right 8px
  .hot
    margin 50px 0 10px 20px
    cursor pointer
  .el-row
    padding-bottom 4px
  .latest
    margin 10px 20px
    div
      width 100%

  // 每日推荐样式
  .daily-title
    margin-top 20px
    margin-bottom 15px
    display flex
    align-items center
    .daily-tip
      font-size 12px
      color #888
      font-weight normal
      margin-left 15px
  .daily-section
    padding 0 20px
  .daily-grid
    display grid
    grid-template-columns repeat(2, 1fr)
    gap 15px
  .daily-song-item
    display flex
    align-items center
    padding 12px
    background-color #1a1a1a
    border-radius 8px
    cursor pointer
    transition all 0.3s ease
    &:hover
      background-color #2a2a2a
      transform translateY(-3px)
      box-shadow 0 5px 15px rgba(0,0,0,0.3)
    .song-cover
      position relative
      width 60px
      height 60px
      border-radius 6px
      overflow hidden
      flex-shrink 0
      img
        width 100%
        height 100%
        object-fit cover
      .play-overlay
        position absolute
        top 0
        left 0
        width 100%
        height 100%
        background-color rgba(0,0,0,0.5)
        display flex
        justify-content center
        align-items center
        opacity 0
        transition opacity 0.3s ease
        i
          font-size 24px
          color white
    &:hover .play-overlay
      opacity 1
    .song-info
      margin-left 15px
      flex 1
      min-width 0
      .song-name
        font-size 14px
        color white
        overflow hidden
        text-overflow ellipsis
        white-space nowrap
      .song-artist
        font-size 12px
        color #888
        margin-top 5px
        overflow hidden
        text-overflow ellipsis
        white-space nowrap
        span
          color #888
    .collect-btn
      padding 10px
      i
        font-size 18px
        color #888
        &.el-icon-star-on
          color #ffc107
        &:hover
          transform scale(1.2)
          transition transform 0.2s ease

  // 推荐歌单样式
  .refresh-btn
    font-size 12px
    color #888
    font-weight normal
    margin-left 15px
    cursor pointer
    display inline-flex
    align-items center
    &:hover
      color #ff4444
    i
      margin-right 3px
      animation spin 1s linear infinite
      animation-play-state paused
    &:hover i
      animation-play-state running

  @keyframes spin
    from
      transform rotate(0deg)
    to
      transform rotate(360deg)

  .playlist-item
    transition all 0.3s ease
    &:hover
      transform scale(1.05)

  // 过渡动画
  .fade-enter-active, .fade-leave-active
    transition all 0.5s ease
  .fade-enter, .fade-leave-to
    opacity 0
    transform translateY(20px)
</style>

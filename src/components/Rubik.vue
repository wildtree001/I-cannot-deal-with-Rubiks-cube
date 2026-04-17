<template>
  <div>
    <el-row>
      <el-col :span="5" :offset="1">
        <el-slider v-model="speed" :min="100" :max="500" :step="100" :vertical="mobile" :height="height" :disabled="status"></el-slider>
      </el-col>
      <el-col :span="5" :offset="off" class="step">
        <span v-transition class="msg">{{steps}}</span>
      </el-col>
      <el-col :span="5" :offset="off">
        <scanner :randomRotate=randomRotateLoading :autoRest=autoRestRunning :acceptString=acceptStringRunning @accept="statusChange" />
        <el-button type="primary" icon="el-icon-refresh" circle @click="randomRotate" :loading=randomRotateLoading :disabled="status"></el-button>
        <el-button type="success" icon="el-icon-success" circle @click="autoRest" :loading=autoRestRunning :disabled="status"></el-button>
        <el-button type="success" icon="el-icon-arrow-right" circle @click="autoRestOneStep" :disabled="status"></el-button>
        <el-button type="warning" icon="el-icon-trophy" circle @click="showLeaderboard"></el-button>
      </el-col>
    </el-row>
    <el-row>
      <el-col :span="23" class="step">
        <span class="msg timer" :class="{ 'timer-active': isTiming, 'timer-complete': isSolved && elapsedTime > 0 }">{{formatTime(elapsedTime)}}</span>
      </el-col>
    </el-row>
    <el-row>
      <el-col :span="23" class="step">
        <span class="msg txt" @click="changePlay" name='txt'>{{play}}</span>
      </el-col>
    </el-row>
    <el-row>
      <el-col :span="23" class="step">
        <span class="msg txt" @click="selectMethod" v-show="play==='练习模式'" name='txt'>{{method}}</span>
      </el-col>
    </el-row>
    <el-dialog :visible.sync="dialogVisible" :width="width">
      <el-select v-model="method" placeholder="请选择">
        <el-option
          v-for="item in options"
          :key="item.value"
          :label="item.label"
          :value="item.value">
        </el-option>
      </el-select>
    </el-dialog>
    <el-dialog title="计时排行榜" :visible.sync="leaderboardVisible" :width="mobile ? '90%' : '600px'" class="leaderboard-dialog">
      <div v-if="leaderboard.length === 0" class="empty-leaderboard">
        <span>暂无记录，快去挑战吧！</span>
      </div>
      <el-table v-else :data="leaderboard" stripe style="width: 100%" class="leaderboard-table">
        <el-table-column
          prop="rank"
          label="排名"
          width="80"
          align="center">
          <template slot-scope="scope">
            <span :class="'rank-' + (scope.$index + 1)">
              <span v-if="scope.$index === 0" class="medal gold">🥇</span>
              <span v-else-if="scope.$index === 1" class="medal silver">🥈</span>
              <span v-else-if="scope.$index === 2" class="medal bronze">🥉</span>
              <span v-else>{{scope.$index + 1}}</span>
            </span>
          </template>
        </el-table-column>
        <el-table-column
          prop="time"
          label="用时"
          width="150"
          align="center">
          <template slot-scope="scope">
            <span :class="'time-' + (scope.$index + 1)">
              {{formatTime(scope.row.time)}}
            </span>
          </template>
        </el-table-column>
        <el-table-column
          prop="steps"
          label="步数"
          width="100"
          align="center">
        </el-table-column>
        <el-table-column
          prop="date"
          label="日期">
        </el-table-column>
      </el-table>
      <span slot="footer" class="dialog-footer">
        <el-button type="danger" @click="clearLeaderboard" size="small">清空记录</el-button>
        <el-button type="primary" @click="leaderboardVisible = false" size="small">关闭</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
import { init, randomRotate, autoRest, autoRestOneStep, randomRotateLoading, autoRestRunning, changeSpeed, acceptStringRunning, stepCount, acceptMethod, clearAll, autoRunOneStep, isTiming, isSolved, getElapsedTime, resetTimer } from '../utils/Rubik.js'
import { initBackground } from '../utils/background.js'
import scanner from './scanner'

export default {
  name: 'Rubik',
  components: {
    scanner
  },
  data () {
    return {
      randomRotateLoading: false,
      autoRestRunning: false,
      acceptStringRunning: false,
      speed: 200,
      off: 3,
      mobile: false,
      height: '',
      width: '',
      steps: 0,
      play: '自由模式',
      method: '请选择样式',
      dialogVisible: false,
      leaderboardVisible: false,
      elapsedTime: 0,
      lastRecordedTime: 0,
      leaderboard: [],
      options: [{
        value: '六面回字',
        label: '六面回字'
      }, {
        value: '四色回字',
        label: '四色回字'
      }, {
        label: '对称棋盘',
        value: '对称棋盘'
      }, {
        label: '循环棋盘',
        value: '循环棋盘'
      }, {
        label: '六面十字',
        value: '六面十字',
      }, {
        label: '四面十字',
        value: '四面十字'
      }, {
        label: '六面彩条',
        value: '六面彩条'
      }, {
        label: '六面三条',
        value: '六面三条'
      }]      
    }
  },

  created() {
    var _this = this;
    document.onkeydown = function(e) {
        let key = window.event.keyCode
        if (key === 32 && !_this.status) {
            _this.autoRestOneStep()
        }
    }
  },

  mounted() {
    if(this._isMobile()) {
      this.off = 4
      this.mobile = true
      this.height = '150px'
      this.width = String(window.innerWidth / 2) + 'px'
    }
    else {
      this.width = String(window.innerWidth / 8) + 'px'
    }
    init(this._isMobile())
    setInterval(this.updateTime, 100)
    initBackground()
    this.loadLeaderboard()

    // LBBRRURRRDDRDDLDLDFFFFFFFFFUUUUUDUBLBDBLBBLLBLRURLBRUD
    // LLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL
    // DBULUFLUBLDFFRLBLRFFDRFLLUUBBRDDUURDFDDBLULRURDRBBRBFF
  },

  methods: {
    async randomRotate() {
      if(this.play === '自由模式') {
        this.randomRotateLoading = true
        randomRotate(this.speed)
        while(this.randomRotateLoading) {
          await this.sleep(this.speed*2)
          this.randomRotateLoading = randomRotateLoading
        }
      }
      else if(this.play === '练习模式') {
        clearAll()
      }
    },

    async autoRest() {
      if(this.play === '自由模式') {
        this.autoRestRunning = true
        autoRest(this.speed)
        while(this.autoRestRunning) {
          await this.sleep(this.speed*2)
          this.autoRestRunning = autoRestRunning
        }
      }
      else if(this.play === '练习模式') {
        switch(this.method) {
          case '六面回字':
            acceptMethod("U' D F' B L R' U' D", this.speed)
            break
          case '四色回字':
            acceptMethod("B2 L R B L2 B F D U' B F R2 F' L R", this.speed)
            break
          case '对称棋盘':
            acceptMethod("L2 R2 F2 B2 U2 D2", this.speed)
            break
          case '循环棋盘':
            acceptMethod("D2 F2 U' B2 F2 L2 R2 D R' B F D' U L R D2 U2 F' U2", this.speed)
            break
          case '六面十字':
            acceptMethod("B2 F' L2 R2 D2 B2 F2 L2 R2 U2 F'", this.speed)
            break
          case '四面十字':
            acceptMethod("D F2 R2 F2 D' U R2 F2 R2 U'", this.speed)
            break
          case '六面彩条':
            acceptMethod("F2 U2 F2 B2 U2 F B", this.speed)
            break
          case '六面三条':
            acceptMethod("U2 L2 U2 L2 U2 L2 U2 R2 U2 R2 U2 R2 U D L2 R2", this.speed)
            break
          default:
            return '请选择样式'
        }
        this.playMethod()
      }
    },

    async autoRestOneStep() {
      if(this.play === '自由模式') {
        this.autoRestRunning = true
        autoRestOneStep(this.speed)
      }
      else if(this.play === '练习模式') {
        this.autoRestRunning = true
        switch(this.method) {
          case '六面回字':
            autoRunOneStep("U' D F' B L R' U' D", this.speed, this.steps)
            break
          case '四色回字':
            autoRunOneStep("B2 L R B L2 B F D U' B F R2 F' L R", this.speed, this.steps)
            break
          case '对称棋盘':
            autoRunOneStep("L2 R2 F2 B2 U2 D2", this.speed, this.steps)
            break
          case '循环棋盘':
            autoRunOneStep("D2 F2 U' B2 F2 L2 R2 D R' B F D' U L R D2 U2 F' U2", this.speed, this.steps)
            break
          case '六面十字':
            autoRunOneStep("B2 F' L2 R2 D2 B2 F2 L2 R2 U2 F'", this.speed, this.steps)
            break
          case '四面十字':
            autoRunOneStep("D F2 R2 F2 D' U R2 F2 R2 U'", this.speed, this.steps)
            break
          case '六面彩条':
            autoRunOneStep("F2 U2 F2 B2 U2 F B", this.speed, this.steps)
            break
          case '六面三条':
            autoRunOneStep("U2 L2 U2 L2 U2 L2 U2 R2 U2 R2 U2 R2 U D L2 R2", this.speed, this.steps)
            break
          default:
            return '请选择样式'
        }
      }

      while(this.autoRestRunning) {
        await this.sleep(this.speed*1.5)
        this.autoRestRunning = autoRestRunning
      }
    },

    async statusChange() {
      this.acceptStringRunning = true
      while(this.acceptStringRunning) {
        await this.sleep(100)
        this.acceptStringRunning = acceptStringRunning
      }
    },

    async playMethod() {
      this.acceptStringRunning = true
      while(this.acceptStringRunning) {
        await this.sleep(this.speed*1.5)
        this.acceptStringRunning = acceptStringRunning
      }
    },

    sleep(ms) {
      return new Promise(resolve => setTimeout(resolve, ms));
    },

    _isMobile() {
      let flag = navigator.userAgent.match(/(phone|pad|pod|iPhone|iPod|ios|iPad|Android|Mobile|BlackBerry|IEMobile|MQQBrowser|JUC|Fennec|wOSBrowser|BrowserNG|WebOS|Symbian|Windows Phone)/i)
      document.getElementsByName('txt').forEach(span => {
        span.style.fontSize = '26px'
      })
      return flag
    },

    updateTime() {
      this.steps = stepCount
      this.elapsedTime = getElapsedTime()
      if (isSolved && this.elapsedTime > 0 && this.elapsedTime !== this.lastRecordedTime) {
        this.addRecord(this.elapsedTime, this.steps)
        this.lastRecordedTime = this.elapsedTime
      }
    },

    formatTime(ms) {
      if (ms === 0) return '00:00.000'
      const minutes = Math.floor(ms / 60000)
      const seconds = Math.floor((ms % 60000) / 1000)
      const milliseconds = Math.floor(ms % 1000)
      return `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}.${String(milliseconds).padStart(3, '0')}`
    },

    loadLeaderboard() {
      const saved = localStorage.getItem('rubiks_leaderboard')
      if (saved) {
        this.leaderboard = JSON.parse(saved)
      }
    },

    saveLeaderboard() {
      localStorage.setItem('rubiks_leaderboard', JSON.stringify(this.leaderboard))
    },

    addRecord(time, steps) {
      const record = {
        time: time,
        steps: steps,
        date: new Date().toLocaleString()
      }
      this.leaderboard.push(record)
      this.leaderboard.sort((a, b) => a.time - b.time)
      this.leaderboard = this.leaderboard.slice(0, 10)
      this.saveLeaderboard()
    },

    showLeaderboard() {
      this.loadLeaderboard()
      this.leaderboardVisible = true
    },

    clearLeaderboard() {
      this.leaderboard = []
      this.saveLeaderboard()
    },

    changePlay() {
      if(this.status)
        return
      if(this.play === '自由模式')
        this.play = '练习模式'
      else
        this.play = '自由模式'
    },

    selectMethod() {
      if(this.status)
        return
      this.dialogVisible = true
    }
  },

  computed: {
    status() {
      return (this.randomRotateLoading || this.autoRestRunning || this.acceptStringRunning)
    }
  },

  watch: {
    speed() {
      changeSpeed(this.speed)
    },

    method() {
      this.dialogVisible = false
      switch(this.method) {
        case '六面回字':
          acceptMethod("U' D F' B L R' U' D", this.speed)
          break
        case '四色回字':
          acceptMethod("B2 L R B L2 B F D U' B F R2 F' L R", this.speed)
          break
        case '对称棋盘':
          acceptMethod("L2 R2 F2 B2 U2 D2", this.speed)
          break
        case '循环棋盘':
          acceptMethod("D2 F2 U' B2 F2 L2 R2 D R' B F D' U L R D2 U2 F' U2", this.speed)
          break
        case '六面十字':
          acceptMethod("B2 F' L2 R2 D2 B2 F2 L2 R2 U2 F'", this.speed)
          break
        case '四面十字':
          acceptMethod("D F2 R2 F2 D' U R2 F2 R2 U'", this.speed)
          break
        case '六面彩条':
          acceptMethod("F2 U2 F2 B2 U2 F B", this.speed)
          break
        case '六面三条':
          acceptMethod("U2 L2 U2 L2 U2 L2 U2 R2 U2 R2 U2 R2 U D L2 R2", this.speed)
          break
        default:
          return '请选择样式'
      }
      this.playMethod()
    }
  }
}
</script>

<style scoped>
.refreash {
  align-content: left;
}

.el-button+.el-button {
  margin-left: 0
}

.step {
  text-align: center;
  margin-top: 10px;
  font-size: 40px;
}

.msg {
  transition: all .3s ease;
  height: 30px;
  padding: 10px;
  overflow: hidden;
  color: blanchedalmond;
}

.msg.v-enter, .msg.v-leave {
  height: 0;
  padding: 0 10px;
  opacity: 0;
}

.txt {
  z-index: 9;
  -webkit-user-select: none;
  cursor: pointer;
}

.timer {
  font-family: 'Courier New', monospace;
  font-size: 36px;
  font-weight: bold;
  letter-spacing: 3px;
  text-shadow: 0 0 10px rgba(0, 255, 0, 0.5);
}

.timer-active {
  color: #00ff00;
  animation: pulse 1s infinite;
}

.timer-complete {
  color: #ffd700;
  text-shadow: 0 0 20px rgba(255, 215, 0, 0.8);
  animation: none;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.7;
  }
}

.empty-leaderboard {
  text-align: center;
  padding: 40px;
  color: #666;
  font-size: 16px;
}

.leaderboard-table {
  font-family: 'Courier New', monospace;
}

.leaderboard-table /deep/ .el-table__row:nth-child(1) {
  background-color: rgba(255, 215, 0, 0.15) !important;
}

.leaderboard-table /deep/ .el-table__row:nth-child(2) {
  background-color: rgba(192, 192, 192, 0.15) !important;
}

.leaderboard-table /deep/ .el-table__row:nth-child(3) {
  background-color: rgba(205, 127, 50, 0.15) !important;
}

.rank-1, .time-1 {
  color: #ffd700;
  font-weight: bold;
  font-size: 16px;
}

.rank-2, .time-2 {
  color: #c0c0c0;
  font-weight: bold;
  font-size: 15px;
}

.rank-3, .time-3 {
  color: #cd7f32;
  font-weight: bold;
  font-size: 14px;
}

.medal {
  font-size: 20px;
}

.medal.gold {
  animation: goldGlow 2s infinite;
}

.medal.silver {
  animation: silverGlow 2s infinite;
}

.medal.bronze {
  animation: bronzeGlow 2s infinite;
}

@keyframes goldGlow {
  0%, 100% {
    filter: drop-shadow(0 0 5px rgba(255, 215, 0, 0.8));
  }
  50% {
    filter: drop-shadow(0 0 15px rgba(255, 215, 0, 1));
  }
}

@keyframes silverGlow {
  0%, 100% {
    filter: drop-shadow(0 0 5px rgba(192, 192, 192, 0.8));
  }
  50% {
    filter: drop-shadow(0 0 15px rgba(192, 192, 192, 1));
  }
}

@keyframes bronzeGlow {
  0%, 100% {
    filter: drop-shadow(0 0 5px rgba(205, 127, 50, 0.8));
  }
  50% {
    filter: drop-shadow(0 0 15px rgba(205, 127, 50, 1));
  }
}
</style>
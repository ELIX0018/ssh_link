<template>
  <div class="ssh-container">
    <div class="ssh-header">
      <div class="header-left">
        <h2>SSH 终端</h2>
      </div>
      <div class="header-right">
        <span class="username">欢迎, {{ username }}</span>
        <button class="btn btn-secondary small" @click="goToKeys">密钥管理</button>
        <button class="btn btn-danger small" @click="logout">退出登录</button>
      </div>
    </div>

    <div class="ssh-content">
      <div v-if="!connected" class="connect-panel">
        <div class="connection-form">
          <h3>连接 SSH</h3>
          
          <div v-if="savedKeys.length > 0" class="saved-keys">
            <label>选择已保存的密钥</label>
            <select v-model="selectedKey" @change="loadKey">
              <option value="">-- 选择密钥 --</option>
              <option v-for="key in savedKeys" :key="key.id" :value="key.id">
                {{ key.name }} ({{ key.host }})
              </option>
            </select>
          </div>
          
          <div class="divider" v-if="savedKeys.length > 0">
            <span>或手动连接</span>
          </div>
          
          <div class="form-group">
            <label>主机地址</label>
            <input 
              type="text" 
              v-model="connection.host" 
              placeholder="例如: 192.168.1.100"
            />
          </div>
          
          <div class="form-group">
            <label>端口</label>
            <input 
              type="number" 
              v-model="connection.port" 
              placeholder="22"
            />
          </div>
          
          <div class="form-group">
            <label>用户名</label>
            <input 
              type="text" 
              v-model="connection.username" 
              placeholder="root"
            />
          </div>
          
          <div class="form-group">
            <label>认证方式</label>
            <select v-model="connection.authType">
              <option value="password">密码认证</option>
              <option value="key">密钥认证</option>
            </select>
          </div>
          
          <div v-if="connection.authType === 'password'" class="form-group">
            <label>密码</label>
            <input 
              type="password" 
              v-model="connection.password" 
              placeholder="输入密码"
            />
          </div>
          
          <div v-if="connection.authType === 'key'" class="form-group">
            <label>私钥</label>
            <textarea 
              v-model="connection.privateKey" 
              placeholder="粘贴私钥内容"
            ></textarea>
          </div>
          
          <div v-if="connection.authType === 'key'" class="form-group">
            <label>密钥密码 (可选)</label>
            <input 
              type="password" 
              v-model="connection.passphrase" 
              placeholder="如果密钥有密码"
            />
          </div>
          
          <div class="form-group checkbox-group">
            <label>
              <input type="checkbox" v-model="saveKeyChecked" />
              保存密钥 (需要登录账户)
            </label>
          </div>
          
          <div v-if="saveKeyChecked" class="save-key-form">
            <div class="form-group">
              <label>密钥名称</label>
              <input 
                type="text" 
                v-model="connection.keyName" 
                placeholder="例如: 我的服务器"
              />
            </div>
          </div>
          
          <button 
            class="btn btn-success" 
            @click="connect" 
            :disabled="connecting"
          >
            <span v-if="connecting" class="loading"></span>
            <span v-else>连接</span>
          </button>
          
          <div v-if="connectError" class="error-message">{{ connectError }}</div>
        </div>
      </div>

      <div v-if="connected" class="terminal-container">
        <div class="terminal-header">
          <span class="connection-info">
            {{ connection.username }}@{{ connection.host }}:{{ connection.port }}
          </span>
          <button class="btn btn-danger small" @click="disconnect">断开连接</button>
        </div>
        <div ref="terminalRef" class="terminal"></div>
      </div>
    </div>
  </div>
</template>

<script>
import { Terminal } from 'xterm'
import { FitAddon } from 'xterm-addon-fit'
import { io } from 'socket.io-client'
import axios from 'axios'

export default {
  name: 'SSH',
  data() {
    return {
      username: localStorage.getItem('username') || '',
      connected: false,
      connecting: false,
      connectError: '',
      selectedKey: '',
      savedKeys: [],
      saveKeyChecked: false,
      connection: {
        host: '',
        port: 22,
        username: '',
        authType: 'password',
        password: '',
        privateKey: '',
        passphrase: '',
        keyName: ''
      },
      socket: null,
      terminal: null,
      fitAddon: null
    }
  },
  mounted() {
    this.loadSavedKeys()
    window.addEventListener('resize', this.handleResize)
  },
  beforeUnmount() {
    window.removeEventListener('resize', this.handleResize)
    if (this.socket) {
      this.socket.disconnect()
    }
    if (this.terminal) {
      this.terminal.dispose()
    }
  },
  methods: {
    async loadSavedKeys() {
      try {
        const token = localStorage.getItem('token')
        const response = await axios.get('/api/ssh-keys', {
          headers: { Authorization: `Bearer ${token}` }
        })
        this.savedKeys = response.data
      } catch (error) {
        console.error('加载密钥失败:', error)
      }
    },
    async loadKey() {
      if (!this.selectedKey) return
      
      try {
        const token = localStorage.getItem('token')
        const response = await axios.post(`/api/ssh-keys/${this.selectedKey}/connect`, {}, {
          headers: { Authorization: `Bearer ${token}` }
        })
        
        const data = response.data
        this.connection = {
          ...this.connection,
          host: data.host,
          port: data.port,
          username: data.username,
          authType: data.auth_type,
          password: data.password || '',
          privateKey: data.private_key || '',
          passphrase: data.passphrase || ''
        }
      } catch (error) {
        console.error('加载密钥失败:', error)
        this.connectError = '加载密钥失败'
      }
    },
    async connect() {
      if (!this.connection.host || !this.connection.username) {
        this.connectError = '请填写主机地址和用户名'
        return
      }
      
      if (this.saveKeyChecked && !this.connection.keyName) {
        this.connectError = '请输入密钥名称'
        return
      }
      
      this.connecting = true
      this.connectError = ''
      
      try {
        if (this.saveKeyChecked) {
          await this.saveKey()
        }
        
        this.initSocket()
        
        const connectData = {
          host: this.connection.host,
          port: parseInt(this.connection.port) || 22,
          username: this.connection.username
        }
        
        if (this.connection.authType === 'password') {
          connectData.password = this.connection.password
        } else {
          connectData.private_key = this.connection.privateKey
          connectData.passphrase = this.connection.passphrase
        }
        
        this.socket.emit('ssh_connect', connectData)
      } catch (error) {
        this.connectError = error.message || '连接失败'
        this.connecting = false
      }
    },
    async saveKey() {
      const token = localStorage.getItem('token')
      const keyData = {
        name: this.connection.keyName,
        host: this.connection.host,
        port: parseInt(this.connection.port) || 22,
        username: this.connection.username,
        auth_type: this.connection.authType
      }
      
      if (this.connection.authType === 'password') {
        keyData.password = this.connection.password
      } else {
        keyData.private_key = this.connection.privateKey
        keyData.passphrase = this.connection.passphrase
      }
      
      await axios.post('/api/ssh-keys', keyData, {
        headers: { Authorization: `Bearer ${token}` }
      })
      
      await this.loadSavedKeys()
    },
    initSocket() {
      const token = localStorage.getItem('token')
      this.socket = io()
      
      this.socket.on('connect', () => {
        this.socket.emit('authenticate', { token })
      })
      
      this.socket.on('auth_success', () => {
        console.log('认证成功')
      })
      
      this.socket.on('auth_error', (data) => {
        this.connectError = data.msg
        this.connecting = false
      })
      
      this.socket.on('ssh_connected', () => {
        this.connecting = false
        this.connected = true
        this.initTerminal()
      })
      
      this.socket.on('ssh_error', (data) => {
        this.connectError = data.msg
        this.connecting = false
        if (this.socket) {
          this.socket.disconnect()
        }
      })
      
      this.socket.on('ssh_output', (data) => {
        if (this.terminal) {
          this.terminal.write(data.data)
        }
      })
      
      this.socket.on('ssh_disconnected', () => {
        this.connected = false
        if (this.terminal) {
          this.terminal.dispose()
          this.terminal = null
        }
      })
    },
    initTerminal() {
      this.terminal = new Terminal({
        cols: 120,
        rows: 40,
        cursorBlink: true,
        theme: {
          background: '#1e1e1e',
          foreground: '#d4d4d4'
        }
      })
      
      this.fitAddon = new FitAddon()
      this.terminal.loadAddon(this.fitAddon)
      
      this.terminal.open(this.$refs.terminalRef)
      this.fitAddon.fit()
      
      this.terminal.onData((data) => {
        if (this.socket) {
          this.socket.emit('ssh_input', { data })
        }
      })
      
      this.terminal.onResize((size) => {
        if (this.socket) {
          this.socket.emit('ssh_resize', {
            width: size.cols,
            height: size.rows
          })
        }
      })
      
      this.handleResize()
    },
    handleResize() {
      if (this.fitAddon) {
        this.fitAddon.fit()
      }
    },
    disconnect() {
      if (this.socket) {
        this.socket.emit('ssh_disconnect')
        setTimeout(() => {
          this.socket.disconnect()
          this.socket = null
        }, 100)
      }
    },
    goToKeys() {
      this.$router.push('/keys')
    },
    logout() {
      localStorage.removeItem('token')
      localStorage.removeItem('username')
      this.$router.push('/login')
    }
  }
}
</script>

<style scoped>
.ssh-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.ssh-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: #16213e;
  border-bottom: 1px solid #0f3460;
}

.header-left h2 {
  color: #e94560;
  margin: 0;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 15px;
}

.username {
  color: #aaa;
  font-size: 14px;
}

.btn.small {
  width: auto;
  padding: 8px 16px;
  font-size: 14px;
}

.ssh-content {
  flex: 1;
  padding: 20px;
  overflow: auto;
}

.connect-panel {
  display: flex;
  justify-content: center;
  padding-top: 50px;
}

.connection-form {
  background: #16213e;
  padding: 30px;
  border-radius: 10px;
  width: 100%;
  max-width: 500px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.connection-form h3 {
  text-align: center;
  color: #e94560;
  margin-bottom: 25px;
}

.saved-keys {
  margin-bottom: 20px;
}

.saved-keys label {
  display: block;
  margin-bottom: 8px;
  color: #eee;
  font-size: 14px;
}

.saved-keys select {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #0f3460;
  border-radius: 5px;
  background: #0f3460;
  color: #fff;
  font-size: 14px;
}

.divider {
  text-align: center;
  margin: 20px 0;
  color: #666;
  position: relative;
}

.divider::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 1px;
  background: #333;
  z-index: 1;
}

.divider span {
  background: #16213e;
  padding: 0 10px;
  position: relative;
  z-index: 2;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  color: #eee;
  font-size: 14px;
}

.checkbox-group input {
  width: auto;
}

.save-key-form {
  background: #0f3460;
  padding: 15px;
  border-radius: 5px;
  margin-bottom: 20px;
}

.terminal-container {
  background: #1e1e1e;
  border-radius: 8px;
  overflow: hidden;
  height: calc(100vh - 140px);
  display: flex;
  flex-direction: column;
}

.terminal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 15px;
  background: #2d2d2d;
  border-bottom: 1px solid #3c3c3c;
}

.connection-info {
  color: #4ec9b0;
  font-family: monospace;
  font-size: 14px;
}

.terminal {
  flex: 1;
  padding: 10px;
  overflow: hidden;
}
</style>

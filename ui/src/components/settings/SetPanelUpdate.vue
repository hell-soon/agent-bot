<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { api } from '../../lib/api'

interface PanelUpdate {
  supported: boolean
  automatic: boolean
  current: string
  available: string
  phase: string
  error: string
}

const state = ref<PanelUpdate>()
const initial = ref('')
const pending = ref(false)
const error = ref('')
const updated = computed(() => Boolean(initial.value && state.value?.current && initial.value !== state.value.current))
const busy = computed(() => pending.value || !['idle', 'error'].includes(state.value?.phase || 'idle'))
const labels: Record<string, string> = {
  checking: 'Проверяем версию…',
  building: 'Собираем новую версию…',
  waiting: 'Ждём завершения текущей работы…',
  restarting: 'Перезапускаем панель…',
}

async function refresh() {
  try {
    state.value = await api<PanelUpdate>('/api/panel-update')
    if (!initial.value)
      initial.value = state.value.current
    error.value = ''
  }
  catch (e) {
    error.value = e instanceof Error
      ? e.message
      : String(e)
  }
}

async function run(action: 'check' | 'install') {
  pending.value = true
  try {
    await api('/api/panel-update', { action })
    await refresh()
  }
  catch (e) {
    error.value = e instanceof Error
      ? e.message
      : String(e)
  }
  finally {
    pending.value = false
  }
}

async function saveAutomatic(event: Event) {
  const checkbox = event.target as HTMLInputElement
  pending.value = true
  try {
    await api('/api/panel-update', { action: 'automatic', enabled: checkbox.checked })
    await refresh()
  }
  catch (e) {
    checkbox.checked = state.value?.automatic ?? false
    error.value = e instanceof Error
      ? e.message
      : String(e)
  }
  finally {
    pending.value = false
  }
}

function reload() {
  window.location.reload()
}

let timer: ReturnType<typeof setInterval>
onMounted(() => {
  void refresh()
  timer = setInterval(refresh, 2000)
})
onUnmounted(() => clearInterval(timer))
</script>

<template>
  <section class="grp">
    <h4>Версия панели</h4>
    <div class="update-card">
      <div
        v-if="state"
        class="versions"
      >
        <div>
          <small>Текущая версия</small>
          <code>{{ state.current.slice(0, 8) || 'неизвестна' }}</code>
        </div>
        <div v-if="state.available">
          <small>Доступна версия</small>
          <code class="available">{{ state.available.slice(0, 8) }}</code>
        </div>
      </div>

      <div
        class="status"
        role="status"
      >
        <p
          v-if="state?.error || error"
          class="bad-t"
        >
          {{ state?.error || error }}
        </p>
        <p v-else-if="!state">
          Загружаем сведения о версии…
        </p>
        <p v-else-if="!state.supported">
          Для обновления запустите панель командой <code>bot ui</code>.
        </p>
        <p v-else-if="labels[state.phase]">
          {{ labels[state.phase] }}
        </p>
      </div>

      <template v-if="state?.supported">
        <div class="set auto-update">
          <label
            class="lbl"
            for="panel-auto-update"
          >
            Автообновление
            <small id="panel-auto-update-hint">Проверка при запуске и каждые 15 минут.</small>
          </label>
          <span class="sw">
            <input
              id="panel-auto-update"
              type="checkbox"
              role="switch"
              aria-describedby="panel-auto-update-hint"
              :checked="state.automatic"
              :disabled="pending"
              @change="saveAutomatic"
            >
            <span aria-hidden="true" />
          </span>
        </div>

        <div class="actions">
          <button
            type="button"
            class="btn"
            :class="{ primary: !state.available && !updated }"
            :disabled="busy"
            @click="run('check')"
          >
            Проверить обновления
          </button>
          <button
            v-if="state.available"
            type="button"
            class="btn primary"
            :disabled="busy"
            @click="run('install')"
          >
            Обновить панель
          </button>
        </div>

        <div
          v-if="updated"
          class="reload"
        >
          <p>Новая версия установлена. Перезагрузите страницу, чтобы её открыть.</p>
          <button
            type="button"
            class="btn primary"
            @click="reload"
          >
            Перезагрузить страницу
          </button>
        </div>
      </template>
    </div>
  </section>
</template>

<style scoped>
.update-card {
  margin-top: 10px;
  padding: 14px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: var(--card);
}

.versions,
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 18px;
}

.versions small {
  display: block;
  margin-bottom: 4px;
  color: var(--muted);
  font-size: 12px;
}

.versions code {
  display: inline-block;
  padding: 3px 8px;
  border-radius: 6px;
  background: var(--sunk);
}

.versions .available {
  background: var(--accent-soft);
  color: var(--accent-text);
}

.status p {
  margin: 10px 0 0;
  overflow-wrap: anywhere;
}

.auto-update {
  margin-top: 12px;
  padding: 10px 0;
  border-top: 1px solid var(--line);
}

.sw input:focus-visible + span {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
}

.sw input:disabled {
  cursor: default;
}

.actions {
  gap: 8px;
  margin-top: 4px;
}

.reload {
  margin-top: 12px;
  padding: 10px;
  border-radius: 10px;
  background: var(--accent-soft);
}

.reload p {
  margin: 0 0 8px;
}
</style>

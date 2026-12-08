<template>
  <div class="scrts-tool">
    <top-bar :menus="menus" :title="title" />

    <v-container fluid class="pa-6">
      <v-alert
        v-if="error"
        type="error"
        variant="tonal"
        class="mb-6"
      >
        {{ error }}
      </v-alert>

      <v-alert
        v-if="status"
        type="success"
        variant="tonal"
        class="mb-6"
      >
        {{ status }}
      </v-alert>

      <!-- COMMAND DICTIONARY -->
      <v-card class="mb-6" rounded="lg" elevation="2">
        <v-card-title class="text-h6 pa-5">
          Command Dictionary
        </v-card-title>

        <v-card-text class="px-5 pb-5">
          <v-row align="center">
            <v-col cols="12" md="4">
              <v-select
                v-model="selectedTarget"
                :items="targets"
                label="Target"
                placeholder="Select a target"
                :loading="loadingTargets"
                :disabled="loadingTargets"
                clearable
                variant="outlined"
                @update:model-value="loadCommands"
                hide-details
              />
            </v-col>

            <v-col cols="12" md="4">
              <v-autocomplete
                v-model="selectedCommand"
                :items="commandNames"
                label="Command"
                placeholder="Type to search commands"
                hide-details
                :disabled="!selectedTarget || loadingCommands"
                :loading="loadingCommands"
                :no-data-text="loadingCommands ? 'Loading commands…' : 'No matching commands'"
                clearable
                :auto-select-first="false"
                variant="outlined"
                @update:model-value="loadCommandDefinition"
              />
            </v-col>

            <v-col cols="12" md="4">
              <v-btn
                color="primary"
                size="large"
                block
                prepend-icon="mdi-plus"
                :disabled="!commandDefinition"
                @click="addCommandToSequence"
              >
                {{ editingEntryId !== null ? 'Update RTS entry' : 'Add command to RTS' }}
              </v-btn>
            </v-col>
          </v-row>

          <v-divider class="my-4" />

          <div v-if="commandDefinition">
            <div class="text-h6 mb-2">
              {{ selectedTarget }} {{ selectedCommand }}
            </div>

            <div
              v-if="commandDefinition.description"
              class="text-body-2 text-medium-emphasis mb-4"
            >
              {{ commandDefinition.description }}
            </div>

            <v-table
              v-if="parameterItems.length"
              density="comfortable"
            >
              <thead>
                <tr>
                  <th>Parameter</th>
                  <th>Value</th>
                  <th>Range</th>
                  <th>Description</th>
                </tr>
              </thead>

              <tbody>
                <tr
                  v-for="item in parameterItems"
                  :key="item.name"
                >
                  <td>
                    <strong>{{ parameterLabel(item) }}</strong>
                    <v-chip
                      v-if="isArrayItem(item)"
                      size="x-small"
                      color="primary"
                      variant="tonal"
                      class="ml-2"
                    >
                      ARRAY
                    </v-chip>
                  </td>

                  <td style="min-width: 200px">
                    <v-select
                      v-if="!isArrayItem(item) && stateOptions(item).length"
                      v-model="paramValues[item.name]"
                      :items="stateOptions(item)"
                      item-title="title"
                      item-value="value"
                      density="comfortable"
                      variant="outlined"
                      hide-details
                      clearable
                    />

                    <v-text-field
                      v-else
                      v-model="paramValues[item.name]"
                      :type="numericType(item) && !isArrayItem(item) ? 'number' : 'text'"
                      :step="numericStep(item)"
                      :placeholder="inputPlaceholder(item)"
                      density="comfortable"
                      variant="outlined"
                      hide-details
                      clearable
                    />
                  </td>

                  <td style="min-width: 140px">
                    {{ rangeText(item) }}
                  </td>

                  <td>
                    {{ item.description || '—' }}
                    <div
                      v-if="item.units"
                      class="text-caption text-medium-emphasis mt-1"
                    >
                      Units: {{ item.units }}
                    </div>
                  </td>
                </tr>
              </tbody>
            </v-table>

            <v-alert
              v-else
              type="info"
              variant="tonal"
              density="compact"
            >
              No editable dictionary parameters found.
            </v-alert>
          </div>

          <v-alert
            v-else
            type="info"
            variant="tonal"
            density="comfortable"
          >
            Select a target and command to load its COSMOS dictionary
            definition.
          </v-alert>
        </v-card-text>
      </v-card>

      <!-- RTS SEQUENCE -->
      <v-card class="mb-6" rounded="lg" elevation="2">
        <v-card-title class="d-flex align-center pa-5">
          <span class="text-h6">RTS Sequence</span>
          <v-spacer />
          <v-file-input
            accept=".c"
            label="Import RTS .c"
            prepend-icon="mdi-file-upload"
            variant="outlined"
            density="compact"
            hide-details
            show-size
            clearable
            :multiple="false"
            style="max-width: 280px"
            @update:model-value="importCFile"
          />
          <v-chip
            color="primary"
            size="default"
            variant="tonal"
          >
            {{ sequence.length }} entries
          </v-chip>
        </v-card-title>

        <v-card-text class="px-5 pb-5">
          <v-alert
            v-if="!sequence.length"
            type="info"
            variant="tonal"
          >
            Add commands above to build the RTS sequence.
          </v-alert>

          <v-table
            v-else
            density="comfortable"
          >
            <thead>
              <tr>
                <th>Order</th>
                <th>Command</th>
                <th>Relative wakeup count (TimeTag)</th>
                <th>Parameters</th>
                <th class="text-right">Actions</th>
              </tr>
            </thead>

            <tbody>
              <tr
                v-for="(entry, index) in sequence"
                :key="entry.id"
              >
                <td>{{ index + 1 }}</td>

                <td>
                  <strong>{{ entry.target }} {{ entry.command }}</strong>
                </td>

                <td style="min-width: 200px">
                  <v-text-field
                    v-model.number="entry.timeTag"
                    type="number"
                    min="0"
                    max="4294967295"
                    density="comfortable"
                    variant="outlined"
                    hide-details
                  />
                </td>

                <td class="text-caption">
                  {{ parameterSummary(entry.params) }}
                </td>

                <td class="text-right text-no-wrap">
                  <v-btn
                    icon="mdi-arrow-up"
                    size="small"
                    variant="text"
                    :disabled="index === 0"
                    aria-label="Move up"
                    @click="moveEntry(index, -1)"
                  />

                  <v-btn
                    icon="mdi-arrow-down"
                    size="small"
                    variant="text"
                    :disabled="index === sequence.length - 1"
                    aria-label="Move down"
                    @click="moveEntry(index, 1)"
                  />

                  <v-btn
                    icon="mdi-pencil"
                    size="small"
                    color="primary"
                    variant="text"
                    aria-label="Edit command"
                    @click="editEntry(index)"
                  />

                  <v-btn
                    icon="mdi-content-copy"
                    size="small"
                    variant="text"
                    aria-label="Duplicate"
                    @click="duplicateEntry(index)"
                  />

                  <v-btn
                    icon="mdi-delete"
                    size="small"
                    color="error"
                    variant="text"
                    aria-label="Remove"
                    @click="removeEntry(index)"
                  />
                </td>
              </tr>
            </tbody>
          </v-table>
        </v-card-text>
      </v-card>

      <!-- OUTPUT SETTINGS -->
      <v-card class="mb-6" rounded="lg" elevation="2">
        <v-card-title class="text-h6 pa-5">
          SC RTS Table Output Settings
        </v-card-title>

        <v-card-text class="px-5 pb-5">
          <v-row>
            <v-col cols="12" sm="6" md="3">
              <v-text-field
                v-model="settings.symbol"
                label="C table symbol"
                hint="Example: SC_RTS_TABLE_1"
                persistent-hint
                variant="outlined"
              />
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-text-field
                v-model.number="settings.tableNumber"
                label="RTS table number"
                type="number"
                min="1"
                max="999"
                variant="outlined"
              />
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-text-field
                v-model.number="settings.bufferWords"
                label="SC_RTS_BUFF_SIZE (words)"
                type="number"
                min="1"
                hint="Capacity in 16-bit words"
                persistent-hint
                variant="outlined"
              />
            </v-col>

            <v-col cols="12" sm="6" md="3">
              <v-select
                v-model="settings.endianness"
                :items="['BIG_ENDIAN', 'LITTLE_ENDIAN']"
                label="Flight CPU byte order"
                variant="outlined"
              />
            </v-col>

            <v-col cols="12" sm="6">
              <v-text-field
                v-model="settings.headerInclude"
                label="SC table header include"
                hint="Example: sc_tbldefs.h"
                persistent-hint
                variant="outlined"
              />
            </v-col>

            <v-col cols="12" sm="6">
              <v-text-field
                v-model="settings.outputFilename"
                label="Output C filename"
                suffix=".c"
                variant="outlined"
              />
            </v-col>
          </v-row>

          <v-alert
            type="warning"
            variant="tonal"
            density="comfortable"
          >
            Verify table number, buffer size, CPU byte order, SC version,
            and symbol against your flight project's definitions before
            compiling or loading the table.
          </v-alert>
        </v-card-text>

        <v-divider />

        <v-card-actions class="pa-5 flex-wrap">
          <v-btn
            color="primary"
            size="x-large"
            variant="elevated"
            prepend-icon="mdi-file-download"
            :loading="building"
            :disabled="!sequence.length"
            @click="generateCFile"
          >
            Build & Download RTS C File
          </v-btn>

          <v-btn
            color="error"
            variant="outlined"
            size="large"
            prepend-icon="mdi-delete-sweep"
            :disabled="!sequence.length"
            @click="clearSequence"
          >
            Clear sequence
          </v-btn>
        </v-card-actions>
      </v-card>

      <!-- GENERATED SOURCE PREVIEW -->
      <v-card
        v-if="generatedSource"
        rounded="lg"
        elevation="2"
        class="mb-6"
      >
        <v-card-title class="text-h6 pa-5">
          Generated C Source Preview
        </v-card-title>

        <v-card-text class="px-5 pb-5">
          <v-textarea
            :model-value="generatedSource"
            label="C source"
            rows="16"
            readonly
            auto-grow
            class="font-monospace"
            variant="outlined"
          />

          <v-btn
            variant="outlined"
            prepend-icon="mdi-content-copy"
            @click="copySource"
          >
            Copy source
          </v-btn>
        </v-card-text>
      </v-card>
    </v-container>
  </div>
</template>


<script>
import { OpenC3Api } from '@openc3/js-common/services'
import { TopBar } from '@openc3/vue-common/components'

export default {
  name: 'ScrtsTool',
  components: { TopBar },

  data() {
    return {
      title: 'cFS SC RTS Generator',
      api: null,
      menus: [{
        label: 'File',
        items: [
          { label: 'Build and Download C Source', command: () => this.generateCFile() },
          { label: 'Clear RTS Sequence', command: () => this.clearSequence() },
        ],
      }],
      targets: [],
      selectedTarget: null,
      commands: [],
      selectedCommand: null,
      commandDefinition: null,
      paramValues: {},
      sequence: [],
      nextEntryId: 1,
      editingEntryId: null,
      settings: {
        symbol: 'SC_RTS_TABLE_3',
        tableNumber: 3,
        bufferWords: 500,
        endianness: 'LITTLE_ENDIAN',
        headerInclude: 'sc_tbldefs.h',
        outputFilename: 'sc_rts',
      },
      loadingTargets: false,
      loadingCommands: false,
      building: false,
      error: '',
      status: '',
      generatedSource: '',
    }
  },

  computed: {
    commandNames() {
      return this.commands.map((command) => command.packet_name || command.name)
        .filter(Boolean).sort()
    },
    parameterItems() {
      return ((this.commandDefinition && this.commandDefinition.items) || [])
        .filter((item) => {
          if (!item || !item.name) return false

          // Exclude parameters with DATA_TYPE = DERIVED
          const dataType = String(item.data_type || '').trim().toUpperCase()

          return dataType !== 'DERIVED'
        })
    },
  },

  created() {
    this.api = new OpenC3Api()
    this.loadTargets()
  },

  methods: {
    // Supports camelCase and snake_case method names across OpenC3 API versions.
    callApi(methodNames, ...args) {
      const names = Array.isArray(methodNames) ? methodNames : [methodNames]
      const methodName = names.find((name) => this.api && typeof this.api[name] === 'function')
      if (!methodName) {
        throw new Error(`OpenC3Api does not expose ${names.join(' / ')} in this version.`)
      }
      return this.api[methodName](...args)
    },

    async loadTargets() {
      this.error = ''
      this.loadingTargets = true
      try {
        const result = await this.callApi(['getTargetNames', 'get_target_names'])
        this.targets = Array.isArray(result) ? result : []
        this.status = `Loaded ${this.targets.length} COSMOS targets.`
      } catch (error) {
        this.error = `Unable to load targets: ${this.errorMessage(error)}`
      } finally {
        this.loadingTargets = false
      }
    },

    async loadCommands(targetName) {
      this.selectedCommand = null
      this.commandDefinition = null
      this.commands = []
      this.paramValues = {}
      this.error = ''
      if (!targetName) return
      this.loadingCommands = true
      try {
        const result = await this.callApi(['getAllCmds', 'get_all_cmds'], targetName)
        this.commands = Array.isArray(result) ? result : []
        this.status = `Loaded ${this.commands.length} commands for ${targetName}.`
      } catch (error) {
        this.error = `Unable to load commands: ${this.errorMessage(error)}`
      } finally {
        this.loadingCommands = false
      }
    },

    async loadCommandDefinition(commandName) {
      this.commandDefinition = null
      this.paramValues = {}
      this.error = ''
      if (!commandName || !this.selectedTarget) return
      try {
        let result = await this.callApi(
          ['getCmd', 'get_cmd'], this.selectedTarget, commandName
        )
        if (Array.isArray(result)) result = result[0]
        this.commandDefinition = result || null
        const values = {}
        for (const item of ((result && result.items) || [])) {
          const dataType = String(item.data_type || '').trim().toUpperCase()
          if (!item || !item.name) continue
          if (dataType === 'DERIVED') continue
          if (this.isArrayItem(item) ||
              (this.isStringItem(item) && !this.stateOptions(item).length)) {
            values[item.name] = this.formatForInput(item, item.default)
          } else if (item.default !== undefined && item.default !== null) {
            values[item.name] = item.default
          } else if (item.states && Object.keys(item.states).length) {
            values[item.name] = Object.keys(item.states)[0]
          } else {
            values[item.name] = ''
          }
        }
        this.paramValues = values
      } catch (error) {
        this.error = `Unable to load command definition: ${this.errorMessage(error)}`
      }
    },

    stateOptions(item) {
      if (!item.states) return []
      return Object.entries(item.states).map(([label, state]) => ({
        title: label,
        value: label,
        rawValue: state && state.value !== undefined ? state.value : label,
      }))
    },

    parameterLabel(item) {
      return `${item.name}${item.required ? ' *' : ''}`
    },

    parameterHint(item) {
      const parts = []
      if (item.description) parts.push(item.description)
      if (item.units) parts.push(`Units: ${item.units}`)
      if (item.minimum !== undefined || item.maximum !== undefined) {
        parts.push(`Range: ${item.minimum ?? '—'} to ${item.maximum ?? '—'}`)
      }
      return parts.join(' · ')
    },

    numericType(item) {
      return ['INT', 'UINT', 'FLOAT', 'UCHAR', 'CHAR', 'UINT8', 'UINT16', 'UINT32',
        'INT8', 'INT16', 'INT32', 'FLOAT32', 'FLOAT64']
        .includes(String(item.data_type || '').toUpperCase())
    },

    numericStep(item) {
      return String(item.data_type || '').toUpperCase().includes('FLOAT') ? 'any' : '1'
    },

    isArrayItem(item) {
      return item.array_size !== undefined && item.array_size !== null
    },

    isStringItem(item) {
      return String(item.data_type || '').toUpperCase() === 'STRING'
    },

    // Range column: size limits for strings and arrays, min/max for the rest.
    rangeText(item) {
      const bits = Number(item.bit_size)
      const maxChars = bits > 0 ? Math.floor(bits / 8) : null

      if (this.isArrayItem(item)) {
        const arrayBits = Number(item.array_size)
        const count = bits > 0 && arrayBits > 0 ? Math.floor(arrayBits / bits) : null
        const parts = [count ? `Max ${count} inputs` : 'Variable number of inputs']
        if (this.isStringItem(item) && maxChars) parts.push(`max ${maxChars} chars each`)
        return parts.join(', ')
      }
      if (this.isStringItem(item)) {
        return maxChars ? `Max ${maxChars} chars` : 'Variable length'
      }
      return `${item.minimum ?? '—'} to ${item.maximum ?? '—'}`
    },

    inputPlaceholder(item) {
      if (this.isArrayItem(item)) {
        return this.isStringItem(item) ? '["a", "b"]' : '[1, 2, 3]'
      }
      return this.isStringItem(item) ? '""' : undefined
    },

    // Turn a stored or default value into the text shown in the input field.
    formatForInput(item, value) {
      const quote = (text) => {
        const mark = String(text).includes('"') ? "'" : '"'
        return `${mark}${text}${mark}`
      }
      const element = (entry) => (this.isStringItem(item) ? quote(entry) : String(entry))

      if (this.isArrayItem(item)) {
        if (Array.isArray(value)) return `[${value.map(element).join(', ')}]`
        return value === undefined || value === null || value === '' ? '[]' : String(value)
      }
      return quote(value ?? '')
    },

    // Remove one matching pair of surrounding "" or ''.
    stripQuotes(value) {
      const text = String(value)
      const match = text.match(/^\s*(["'])([\s\S]*)\1\s*$/)
      return match ? match[2] : text
    },

    // Split "[a, b, c]" into elements. Commas inside quotes are preserved.
    splitArray(name, value) {
      const text = String(value).trim()
      if (!text.startsWith('[') || !text.endsWith(']')) {
        throw new Error(`Parameter ${name} is an array. Use brackets, e.g. [1, 2, 3].`)
      }
      const inner = text.slice(1, -1).trim()
      const parts = []
      const token = /\s*("[^"]*"|'[^']*'|[^,"']+)\s*(,|$)/y
      while (token.lastIndex < inner.length) {
        const match = token.exec(inner)
        if (!match || (match[2] === ',' && token.lastIndex === inner.length)) {
          throw new Error(`Parameter ${name} has a badly formed array: ${text}`)
        }
        parts.push(match[1].trim())
      }
      return parts
    },

    // Convert one scalar value (or array element) to its dictionary type.
    convertValue(item, name, value) {
      if (this.isStringItem(item)) return this.stripQuotes(value)
      if (!this.numericType(item)) {
        return typeof value === 'string' ? this.stripQuotes(value) : value
      }

      const text = typeof value === 'string' ? this.stripQuotes(value).trim() : value
      const numericValue = Number(text)

      if (text === '' || !Number.isFinite(numericValue)) {
        throw new Error(
          `Parameter ${name} must be a valid number. Received: ${value}`
        )
      }

      const dataType = String(item.data_type || '').toUpperCase()

      // Integer dictionary types must receive whole numbers.
      if (!dataType.includes('FLOAT') && !Number.isInteger(numericValue)) {
        throw new Error(
          `Parameter ${name} must be a whole number. Received: ${value}`
        )
      }

      return numericValue
    },

    cleanParameters(params) {
      const clean = {}

      const itemMap = new Map(
        this.parameterItems.map((item) => [item.name, item])
      )

      for (const [name, value] of Object.entries(params || {})) {
        const item = itemMap.get(name)

        if (!item) continue

        if (value === '' || value === null || value === undefined) continue

        // State dropdowns already hold the exact state name.
        if (!this.isArrayItem(item) && this.stateOptions(item).length) {
          clean[name] = value
        } else if (this.isArrayItem(item)) {
          clean[name] = this.splitArray(name, value)
            .map((element) => this.convertValue(item, name, element))
        } else {
          clean[name] = this.convertValue(item, name, value)
        }
      }

      return clean
    },

    computeCfsChecksum(bytes) {
      let checksum = 0xFF

      for (let i = 0; i < bytes.length; i++) {
        checksum ^= bytes[i] & 0xFF
      }

      return checksum & 0xFF
    },

    validateCfsChecksum(bytes) {
      let checksum = 0xFF

      for (let i = 0; i < bytes.length; i++) {
        checksum ^= bytes[i] & 0xFF
      }

      return (checksum & 0xFF) === 0
    },

    addCommandToSequence() {
      if (!this.commandDefinition) return

      this.error = ''
      let params
      try {
        params = this.cleanParameters(this.paramValues)
      } catch (error) {
        this.status = ''
        this.error = this.errorMessage(error)
        return
      }

      const updatedEntry = {
        target: this.selectedTarget,
        command: this.selectedCommand,
        params,
      }

      if (this.editingEntryId !== null) {
        const index = this.sequence.findIndex(
          (entry) => entry.id === this.editingEntryId
        )
        if (index !== -1) {
          this.sequence.splice(index, 1, {
            ...this.sequence[index],
            ...updatedEntry,
          })
          this.status = `Updated ${updatedEntry.target} ${updatedEntry.command}.`
        }
        this.editingEntryId = null
        return
      }

      this.sequence.push({
        id: this.nextEntryId++,
        ...updatedEntry,
        timeTag: 0,
      })
      this.status = `Added ${updatedEntry.target} ${updatedEntry.command} to the sequence.`
    },

    async editEntry(index) {
      const entry = this.sequence[index]
      if (!entry) return

      this.error = ''
      this.status = ''
      try {
        this.selectedTarget = entry.target
        await this.loadCommands(entry.target)
        this.selectedCommand = entry.command
        await this.loadCommandDefinition(entry.command)
        if (!this.commandDefinition) {
          throw new Error(`Unable to load dictionary definition for ${entry.target} ${entry.command}.`)
        }
        const values = { ...this.paramValues, ...(entry.params || {}) }
        // Put brackets and quotes back on saved arrays and strings.
        for (const item of this.parameterItems) {
          if (!Object.prototype.hasOwnProperty.call(entry.params || {}, item.name)) continue
          if (this.isArrayItem(item) ||
              (this.isStringItem(item) && !this.stateOptions(item).length)) {
            values[item.name] = this.formatForInput(item, entry.params[item.name])
          }
        }
        this.paramValues = values
        this.editingEntryId = entry.id
        this.status = `Editing entry ${index + 1}: ${entry.target} ${entry.command}. Update the fields, then select Update RTS entry.`
      } catch (error) {
        this.editingEntryId = null
        this.error = `Unable to edit entry: ${this.errorMessage(error)}`
      }
    },

    parameterSummary(params) {
      const entries = Object.entries(params || {})
      return entries.length ? entries.map(([key, value]) =>
        `${key}=${Array.isArray(value) || value === '' ? JSON.stringify(value) : value}`).join(', ') : 'No parameters'
    },

    moveEntry(index, direction) {
      const destination = index + direction
      if (destination < 0 || destination >= this.sequence.length) return
      const copy = [...this.sequence]
      const [entry] = copy.splice(index, 1)
      copy.splice(destination, 0, entry)
      this.sequence = copy
    },

    duplicateEntry(index) {
      const source = this.sequence[index]
      if (!source) return
      this.sequence.splice(index + 1, 0, {
        ...JSON.parse(JSON.stringify(source)),
        id: this.nextEntryId++,
      })
    },

    removeEntry(index) {
      const removed = this.sequence[index]
      this.sequence.splice(index, 1)
      if (removed && removed.id === this.editingEntryId) {
        this.editingEntryId = null
      }
    },

    clearSequence() {
      this.sequence = []
      this.editingEntryId = null
      this.generatedSource = ''
      this.status = 'RTS sequence cleared.'
    },

    async buildPacket(entry) {
      // Ask OpenC3 to construct the command packet.
      const response = await this.callApi(
        ['buildCmd', 'build_cmd'],
        entry.target,
        entry.command,
        entry.params
      )

      const buffer = this.findCommandBuffer(response)

      if (buffer === undefined || buffer === null) {
        const shape = this.describeResponse(response)

        throw new Error(
          `OpenC3 build_cmd returned no recognizable "buffer". Response shape: ${shape}.`
        )
      }

      // Convert the OpenC3 buffer into a normal byte array.
      const bytes = this.toByteArray(buffer)

      // Standard cFS CCSDS command packets require at least 8 bytes.
      if (bytes.length < 8) {
        throw new Error(
          `Command packet is too short for a cFS command header: ${bytes.length} bytes.`
        )
      }

      // CCSDS packet length field is bytes 4-5.
      // Total packet size = CCSDS length field + 7.
      const ccsdsLength = (bytes[4] << 8) | bytes[5]
      const expectedLength = ccsdsLength + 7

      if (expectedLength !== bytes.length) {
        throw new Error(
          `CCSDS packet length mismatch: header indicates ${expectedLength} bytes, ` +
          `but OpenC3 returned ${bytes.length} bytes.`
        )
      }

      // Standard cFS command secondary header checksum offset.
      const checksumOffset = 7

      // cFS calculates the checksum with this byte set to zero.
      bytes[checksumOffset] = 0x00

      // Calculate checksum over the entire packet.
      const checksum = this.computeCfsChecksum(bytes)

      // Insert the calculated checksum.
      bytes[checksumOffset] = checksum

      // Verify the completed packet.
      if (!this.validateCfsChecksum(bytes)) {
        throw new Error('Generated cFS command checksum failed validation.')
      }

      return bytes
    },

    findCommandBuffer(value, depth = 0) {
      if (depth > 6 || value === null || value === undefined) return undefined

      // The documented build_cmd result is a hash/object with a buffer member.
      if (typeof value === 'object' && !ArrayBuffer.isView(value) &&
          !(value instanceof ArrayBuffer) && !Array.isArray(value)) {
        if (value.result === 'ERROR' || value.status === 'ERROR') {
          throw new Error(value.message || value.error || 'COSMOS build_cmd reported an error.')
        }
        if (Object.prototype.hasOwnProperty.call(value, 'buffer')) {
          return value.buffer
        }

        // Some API clients wrap JSON-RPC results in data/result/response.
        for (const key of ['result', 'data', 'response', 'body']) {
          if (value[key] !== undefined) {
            const found = this.findCommandBuffer(value[key], depth + 1)
            if (found !== undefined) return found
          }
        }
      }
      return undefined
    },

    describeResponse(value) {
      if (value === null) return 'null'
      if (value === undefined) return 'undefined'
      if (Array.isArray(value)) return `Array(length=${value.length})`
      if (value instanceof ArrayBuffer) return `ArrayBuffer(byteLength=${value.byteLength})`
      if (ArrayBuffer.isView(value)) {
        return `${value.constructor.name}(byteLength=${value.byteLength})`
      }
      if (typeof value === 'string') return `string(length=${value.length})`
      if (typeof value === 'object') {
        const summary = {}
        for (const key of Object.keys(value)) {
          const item = value[key]
          summary[key] = key.toLowerCase().includes('param')
            ? '[omitted]'
            : (item === null ? 'null' : Array.isArray(item)
              ? `Array(${item.length})`
              : typeof item)
        }
        return JSON.stringify(summary)
      }
      return typeof value
    },

    toByteArray(value) {
      // Native ArrayBuffer
      if (value instanceof ArrayBuffer) {
        return Array.from(new Uint8Array(value))
      }

      // Typed arrays
      if (ArrayBuffer.isView(value)) {
        return Array.from(
          new Uint8Array(value.buffer, value.byteOffset, value.byteLength)
        )
      }

      // Normal JavaScript byte array
      if (Array.isArray(value)) {
        return value.map((byte) => {
          const number = Number(byte)

          if (!Number.isInteger(number) || number < 0 || number > 255) {
            throw new Error(`Invalid packet byte returned by COSMOS: ${byte}`)
          }

          return number
        })
      }

      // OpenC3 serialized Ruby string
      if (value && typeof value === 'object') {

        // Handle Ruby JSON raw representation
        if (value.raw !== undefined && value.raw !== null) {
          return this.toByteArray(value.raw)
        }

        // Handle Node.js Buffer
        if (value.type === 'Buffer' && Array.isArray(value.data)) {
          return this.toByteArray(value.data)
        }

        // Handle generic data wrapper
        if (Array.isArray(value.data)) {
          return this.toByteArray(value.data)
        }

        // Handle base64
        if (typeof value.base64 === 'string') {
          return Array.from(
            atob(value.base64),
            (character) => character.charCodeAt(0)
          )
        }

        if (
          value.encoding === 'base64' &&
          typeof value.value === 'string'
        ) {
          return Array.from(
            atob(value.value),
            (character) => character.charCodeAt(0)
          )
        }
      }

      // Binary string
      if (typeof value === 'string') {
        return Array.from(value, (character) => {
          const code = character.charCodeAt(0)

          if (code > 255) {
            throw new Error(
              'COSMOS returned a non-byte Unicode string.'
            )
          }

          return code
        })
      }

      throw new Error(
        `Unsupported COSMOS packet buffer type: ${this.describeResponse(value)}`
      )
    },

    writeUint32(value, endianness) {
      const number = Number(value)
      if (!Number.isInteger(number) || number < 0 || number > 0xffffffff) {
        throw new Error(`TimeTag must be an unsigned 32-bit integer: ${value}`)
      }
      const bytes = [
        (number >>> 24) & 0xff, (number >>> 16) & 0xff,
        (number >>> 8) & 0xff, number & 0xff,
      ]
      return endianness === 'LITTLE_ENDIAN' ? bytes.reverse() : bytes
    },

    cByteArray(bytes) {
      const lines = []
      for (let index = 0; index < bytes.length; index += 12) {
        lines.push('    ' + bytes.slice(index, index + 12)
          .map((byte) => `0x${byte.toString(16).padStart(2, '0')}`).join(', '))
      }
      return lines.join(',\n')
    },

    validateSettings() {
      if (!/^[A-Za-z_][A-Za-z0-9_]*$/.test(String(this.settings.symbol || ''))) {
        throw new Error('C table symbol must be a valid C identifier.')
      }
      const tableNumber = Number(this.settings.tableNumber)
      if (!Number.isInteger(tableNumber) || tableNumber < 1 || tableNumber > 999) {
        throw new Error('RTS table number must be between 1 and 999.')
      }
      const words = Number(this.settings.bufferWords)
      if (!Number.isInteger(words) || words < 1) {
        throw new Error('SC_RTS_BUFF_SIZE must be a positive number of 16-bit words.')
      }
      if (!this.settings.headerInclude || /["\\\r\n]/.test(this.settings.headerInclude)) {
        throw new Error('Header include must be a simple header filename.')
      }
      return words * 2
    },

    async generateCFile() {
      this.error = ''
      this.status = ''
      this.building = true
      try {
        const capacity = this.validateSettings()
        const manifestEntries = []
        const bytes = []
        for (const entry of this.sequence) {
          const packet = await this.buildPacket(entry)

          // Save the exact packet bytes for the generated manifest.
          manifestEntries.push({ entry, packet })

          // SC_RtsEntryHeader_t is the 32-bit TimeTag; packet bytes follow it.
          bytes.push(...this.writeUint32(entry.timeTag, this.settings.endianness))
          bytes.push(...packet)

          // Preserve 16-bit alignment between variable-length entries.
          if (bytes.length % 2) bytes.push(0)
        }
        if (bytes.length > capacity) {
          throw new Error(
            `Sequence uses ${bytes.length} bytes; configured buffer holds ${capacity}.`
          )
        }
        while (bytes.length < capacity) bytes.push(0)

        const symbol = this.settings.symbol
        const tableNumber = String(this.settings.tableNumber).padStart(3, '0')
        const tableName = `RTS_TBL${tableNumber}`
        const filename = `${this.safeFilename(this.settings.outputFilename)}.c`
        this.generatedSource = [
          '/* Generated by the OpenC3 cFS Stored Command RTS Builder. */',
          '/* Verify mission-specific SC table definitions before compiling. */',
          '',
          this.buildCommandManifest(manifestEntries),
          '',
          '#include <stdint.h>',
          '#include "cfe_tbl_filedef.h"',
          `#include "${this.settings.headerInclude}"`,
          '',
          `uint8_t ${symbol}[${capacity}] = {`,
          this.cByteArray(bytes),
          '};',
          '',
          `CFE_TBL_FILEDEF(${symbol}, "SC.${tableName}",`,
          `                "Generated SC RTS table ${tableNumber}",`,
          `                "${tableName}.tbl")`,
          '',
        ].join('\n')
        this.downloadText(filename, this.generatedSource)
        this.status =
          `Generated ${filename} with ${this.sequence.length} entries and ${capacity} bytes. ` +
          'No commands were transmitted.'
      } catch (error) {
        this.error = `Unable to generate RTS table: ${this.errorMessage(error)}`
      } finally {
        this.building = false
      }
    },

    parseImportedCFile(source) {
      // Rebuild the sequence only from the human-readable command manifest.
      // No private JSON metadata block is written or required.
      const parsed = this.parseLegacyManifest(source)
      return {
        settings: parsed.settings,
        sequence: parsed.sequence,
        legacy: true,
      }
    },

    parseLegacyManifest(source) {
      const start = source.indexOf('RTS COMMAND MANIFEST')
      const end = source.indexOf('END RTS COMMAND MANIFEST')
      if (start === -1 || end <= start) {
        throw new Error('No human-readable RTS COMMAND MANIFEST was found in this C file.')
      }

      const lines = source.slice(start, end).split(/\r?\n/)
      const entries = []
      const settings = {}
      let current = null
      let readingParams = false
      let readingSettings = false

      const parseValue = (value) => {
        const trimmed = value.trim()
        try { return JSON.parse(trimmed) } catch (error) { return trimmed }
      }

      for (const rawLine of lines) {
        const line = rawLine.replace(/^\s*\*\s?/, '').trim()
        if (line === 'Output Settings:') {
          readingSettings = true
          readingParams = false
          continue
        }
        if (/^ENTRY\s+\d+$/i.test(line)) {
          if (current) entries.push(current)
          current = { target: '', command: '', params: {}, timeTag: 0 }
          readingParams = false
          readingSettings = false
          continue
        }

        if (readingSettings && !current) {
          const settingMatch = line.match(/^(C Symbol|RTS Table Number|Buffer Words|Endianness|Header Include|Output Filename):\s*(.*)$/i)
          if (settingMatch) {
            const keyMap = {
              'c symbol': 'symbol',
              'rts table number': 'tableNumber',
              'buffer words': 'bufferWords',
              'endianness': 'endianness',
              'header include': 'headerInclude',
              'output filename': 'outputFilename',
            }
            const key = keyMap[settingMatch[1].toLowerCase()]
            const rawValue = settingMatch[2].trim()
            settings[key] = ['tableNumber', 'bufferWords'].includes(key)
              ? Number(rawValue)
              : rawValue
          }
          continue
        }

        if (!current) continue

        const timeMatch = line.match(/^TimeTag:\s*(\d+)/i)
        if (timeMatch) {
          current.timeTag = Number(timeMatch[1])
          continue
        }
        const cosmosMatch = line.match(/^COSMOS:\s*(\S+)\s+(.+)$/i)
        if (cosmosMatch) {
          current.target = cosmosMatch[1]
          current.command = cosmosMatch[2].trim()
          continue
        }
        if (line === 'Parameters:') {
          readingParams = true
          continue
        }
        if (line.startsWith('Packet Length:') || line.startsWith('Packet Bytes:') || line.startsWith('--------------------')) {
          readingParams = false
          continue
        }
        if (readingParams) {
          const paramMatch = line.match(/^([^=]+?)\s*=\s*(.*)$/)
          if (paramMatch) current.params[paramMatch[1].trim()] = parseValue(paramMatch[2])
        }
      }
      if (current) entries.push(current)

      const validEntries = entries.filter((entry) => entry.target && entry.command)
      if (!validEntries.length) {
        throw new Error('No valid RTS command entries could be read from the manifest.')
      }
      return { settings, sequence: validEntries }
    },

    async importCFile(fileOrFiles) {
      this.error = ''
      this.status = ''
      const file = Array.isArray(fileOrFiles) ? fileOrFiles[0] : fileOrFiles
      if (!file) return

      if (!file.name || !file.name.toLowerCase().endsWith('.c')) {
        this.error = 'Please select a generated .c file.'
        return
      }

      try {
        const source = await file.text()
        const imported = this.parseImportedCFile(source)
        if (!imported.sequence.length) {
          throw new Error('The C file does not contain any RTS entries.')
        }

        if (imported.settings) {
          this.settings = { ...this.settings, ...imported.settings }
        }

        this.sequence = imported.sequence.map((entry) => ({
          id: this.nextEntryId++,
          target: entry.target,
          command: entry.command,
          params: { ...(entry.params || {}) },
          timeTag: Number(entry.timeTag),
        }))
        this.editingEntryId = null
        this.generatedSource = ''
        const restoredSettings = imported.settings && Object.keys(imported.settings).length
        this.status = `Imported ${file.name}: restored ${this.sequence.length} RTS entries from the human-readable manifest. ` +
          (restoredSettings
            ? 'Command parameters, TimeTags, and output settings were restored.'
            : 'Command parameters and TimeTags were restored; review output settings before rebuilding.')
      } catch (error) {
        this.error = `Unable to import RTS file: ${this.errorMessage(error)}`
      }
    },

    buildCommandManifest(manifestEntries) {
      const lines = [
        '/*',
        ' * RTS COMMAND MANIFEST',
        ' * ====================',
        ' *',
        ' * Each packet hex dump below is the exact byte sequence',
        ' * inserted into the generated RTS table byte array.',
        ' *',
        ' * Output Settings:',
        ` *   C Symbol: ${this.settings.symbol}`,
        ` *   RTS Table Number: ${this.settings.tableNumber}`,
        ` *   Buffer Words: ${this.settings.bufferWords}`,
        ` *   Endianness: ${this.settings.endianness}`,
        ` *   Header Include: ${this.settings.headerInclude}`,
        ` *   Output Filename: ${this.settings.outputFilename}`,
        ' *',
      ]

      manifestEntries.forEach(({ entry, packet }, index) => {
        lines.push(` * ENTRY ${index + 1}`)
        lines.push(' * --------------------')
        lines.push(` * TimeTag: ${entry.timeTag}`)
        lines.push(` * COSMOS: ${entry.target} ${entry.command}`)

        const params = Object.entries(entry.params || {})

        if (params.length) {
          lines.push(' * Parameters:')

          params.forEach(([name, value]) => {
            lines.push(
              ` *   ${name} = ${this.formatManifestValue(value)}`
            )
          })
        } else {
          lines.push(' * Parameters: (none)')
        }

        lines.push(` * Packet Length: ${packet.length} bytes`)
        lines.push(' * Packet Bytes (hex):')

        if (packet.length === 0) {
          lines.push(' *   (empty packet)')
        } else {
          for (let i = 0; i < packet.length; i += 16) {
            const chunk = packet
              .slice(i, i + 16)
              .map(byte => byte.toString(16).padStart(2, '0').toUpperCase())
              .join(' ')

            const offset = i.toString(16).padStart(4, '0').toUpperCase()
            lines.push(` *   ${offset}: ${chunk}`)
          }
        }

        lines.push(' *')
      })

      lines.push(' * END RTS COMMAND MANIFEST')
      lines.push(' */')

      return lines.join('\n')
    },

    formatManifestValue(value) {
      let formatted

      if (value === null || value === undefined) {
        formatted = 'NULL'
      } else if (typeof value === 'string') {
        formatted = JSON.stringify(value)
      } else if (typeof value === 'object') {
        formatted = JSON.stringify(value)
      } else {
        formatted = String(value)
      }

      // Keep parameter values from accidentally breaking the C comment.
      return formatted
        .replace(/\*\//g, '* /')
        .replace(/\r?\n/g, ' ')
    },

    safeFilename(value) {
      const safe = String(value || 'sc_rts_table').replace(/\.c$/i, '')
        .replace(/[^A-Za-z0-9_-]/g, '_')
      return safe || 'sc_rts_table'
    },

    downloadText(filename, text) {
      const blob = new Blob([text], { type: 'text/x-csrc;charset=utf-8' })
      const url = URL.createObjectURL(blob)
      const link = document.createElement('a')
      link.href = url
      link.download = filename
      document.body.appendChild(link)
      link.click()
      document.body.removeChild(link)
      URL.revokeObjectURL(url)
    },

    async copySource() {
      try {
        await navigator.clipboard.writeText(this.generatedSource)
        this.status = 'C source copied to clipboard.'
      } catch (error) {
        this.error = `Unable to copy source: ${this.errorMessage(error)}`
      }
    },

    errorMessage(error) {
      if (!error) return 'Unknown error'
      if (typeof error === 'string') return error
      return error.message || JSON.stringify(error)
    },
  },
}
</script>

<style scoped>
.scrts-tool {
  width: 100%;
}
.font-monospace :deep(textarea) {
  font-family: monospace;
}
</style>
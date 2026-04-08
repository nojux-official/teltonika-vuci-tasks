<template>
  <div class="example" style="padding: 24px; display: flex; flex-direction: column; align-items: stretch; width: 100%;">
    <vuci-typed-section
      ref="typedSection"
      uci-config="task-components"
      type="interface"
      :columns="columns"
    >
      <template #name="{ s }">
        {{ s.name }}
      </template>
      
      <template #address="{ s }">
        {{ s.address }}
      </template>
      
      <template #netmask="{ s }">
        {{ s.netmask }}
      </template>

      <template #action="{ s }">
        <a-button size="small" @click="showModal(s)">Edit</a-button>
      </template>
      
    </vuci-typed-section>

    <div style="display:flex; ">
      <a-form layout="inline">
        <a-form-item label="Interface name" style="font-size: 16px;">
          <a-input v-model="name" size="large" style="width: 220px" placeholder="e.g. lan"/>
        </a-form-item>
        <a-button size="large" :disabled="!name"
          @click="handleCreate()">Create
        </a-button>
      </a-form>
    </div>

    <a-modal
      v-model="showEditModal"
      :title="'Edit ' + editValues.name"
      @ok="handleSave"
      @cancel="handleReject"
    >
      <a-form>
        <a-form-item label="Interface name">
          <a-input v-model="editValues.name" />
        </a-form-item>
        <a-form-item label="Protocol">
          <a-select v-model="editValues.protocol">
            <a-select-option value="dhcp" default>
              DHCP
            </a-select-option>
            <a-select-option value="static">
              Static
            </a-select-option>
          </a-select>
        </a-form-item>
        <a-form-item label="Address" v-show="editValues.protocol=='static'">
          <a-input v-model="editValues.address" />
        </a-form-item>
        <a-form-item label="Netmask" v-show="editValues.protocol=='static'">
          <a-input v-model="editValues.netmask" />
        </a-form-item>
        <a-form-item label="Gateway" v-show="editValues.protocol=='static'">
          <a-input v-model="editValues.gateway" />
        </a-form-item>
        <a-form-item label="DNS" v-show="editValues.protocol=='static'">
          <a-input v-model="editValues.dns" />
        </a-form-item>
      </a-form>
    </a-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showEditModal: false,
      editValues: {},
      name: '',
      page: 1,
      totalPages: 1
    };
  },

  computed: {
    columns () {
      return [
        {
          name: 'name',
          label: 'Interface name'
        },
        {
          name: 'address',
          label: 'Address'
        },
        {
          name: 'netmask',
          label: 'Netmask'
        },
        {
          name: 'action',
          label: 'Actions',
          width: 200
        }
      ]
    },
  },
  methods: {
    handleCreate() {
      if (!this.name) return;
      
      const id = this.$uci.add('task-components', 'interface', this.name);
      
      this.$uci.set('task-components', id, 'name', this.name);
      this.$uci.set('task-components', id, 'protocol', 'dhcp');
      
      this.$uci.save().then(() => {
        this.$uci.apply();
        this.$message.success('Interface created successfully');
        this.name = '';
        
        return this.reload();
      }).then(() => {
        const s = this.$uci.get('task-components', id);
        this.showModal(s);
      }).catch(err => {
        this.$message.error('Failed to create interface: ' + err.message);
      });
    },

    handleSave() {
      
      const id = this.editValues.key;
      const name = this.editValues.name;
      const protocol = this.editValues.protocol;
      const address = this.editValues.address;
      const netmask = this.editValues.netmask;
      const gateway = this.editValues.gateway;
      const dns = this.editValues.dns;

      this.$uci.set('task-components', id, 'name', name);
      this.$uci.set('task-components', id, 'protocol', protocol);
      this.$uci.set('task-components', id, 'address', address);
      this.$uci.set('task-components', id, 'netmask', netmask);
      this.$uci.set('task-components', id, 'gateway', gateway);
      this.$uci.set('task-components', id, 'dns', dns);

      this.$uci.save().then(() => {
        this.$uci.apply();
        this.showEditModal = false;
        this.$message.success('Interface updated successfully');
        return this.reload();
      }).catch(err => {
        this.$message.error('Failed to update interface: ' + err.message);
      });
    },

    showModal(s) {
      this.editValues = {
        key: s['.name'],
        name: s.name || '',
        protocol: s.protocol || 'dhcp',
        address: s.address || '',
        netmask: s.netmask || '',
        gateway: s.gateway || '',
        dns: s.dns || ''
      };
      this.showEditModal = true;
    },

    hideModal() {
      this.reload();
      this.showEditModal = false;
    },

    handleReject() {
      this.showEditModal = false;
      this.reload();
    },

    reload() {
      delete this.$uci.state.values['task-components'];
      return this.$uci.load('task-components').then(() => {
        this.$refs.typedSection.load();
      });
    },
  }
}
</script>

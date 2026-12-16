<script>
export default {
    name: 'LabelGroupTree',
    props: {
        nodes: { type: Array, required: true },
        collapsedNodes: { type: Object, required: true },
        groupStudyCount: { type: Object, required: true },
        labelStudyCount: { type: Object, required: true },
        countsEnabled: { type: Boolean, required: true },
        selectedLabel: { type: Function, required: true },
        selectedGroup: { type: Function, required: true }
    },
    methods: {
        isCollapsed(node) {
            return this.collapsedNodes[node.id] ?? node.collapsed;
        },
        toggle(node) {
            this.$emit('toggle', node, !this.isCollapsed(node));
        },
        selectGroup(node) {
            this.$emit('select-group', node);
        },
        select(label) {
            this.$emit('select', label);
        },
        countFor(node) {
            return this.groupStudyCount[node.countKey];
        }
    }
}
</script>

<template>
    <li class="label-group-tree">
        <ul>
        <li v-for="node in nodes" :key="node.id" class="label-group-node">
            <div class="label-group-header">
                <button class="label-group-toggle" type="button" :aria-expanded="!isCollapsed(node)"
                    :class="{ 'active': selectedGroup(node) }" @click="toggle(node); selectGroup(node)">
                    <i class="fa" :class="isCollapsed(node) ? 'fa-angle-right' : 'fa-angle-down'"></i>
                    <i class="fa" :class="node.icon"></i>
                    {{ node.name }}
                </button>
                <span v-if="countsEnabled" class="study-count ms-auto">{{ countFor(node) }}</span>
            </div>
            <ul v-show="!isCollapsed(node)" class="label-group-contents">
                <li v-if="node.exactLabel" :class="{ 'active': selectedLabel(node.exactLabel) }"
                    :title="node.exactLabel" @click="select(node.exactLabel)">
                    <i class="fa fa-tag label-icon"></i>{{ node.exactLabel }}
                    <span v-if="countsEnabled" class="study-count ms-auto">{{ labelStudyCount[node.exactLabel] }}</span>
                </li>
                <LabelGroupTree v-if="node.children.length > 0" :nodes="node.children"
                    :collapsed-nodes="collapsedNodes" :group-study-count="groupStudyCount"
                    :label-study-count="labelStudyCount" :counts-enabled="countsEnabled"
                    :selected-label="selectedLabel" :selected-group="selectedGroup"
                    @toggle="(child, collapsed) => $emit('toggle', child, collapsed)"
                    @select="(label) => $emit('select', label)"
                    @select-group="(group) => $emit('select-group', group)" />
            </ul>
        </li>
        </ul>
    </li>
</template>

<style scoped>
.label-group-tree,
.label-group-tree ul,
.label-group-tree li {
    display: block;
    width: 100%;
    list-style: none;
    margin: 0;
    padding: 0;
}

.label-group-header {
    display: flex;
    align-items: center;
    width: 100%;
    min-height: 35px;
    background: var(--nav-side-sub-bg-color);
    font-weight: 600;
}

.label-group-header:hover {
    background-color: var(--nav-side-selected-bg-color);
}

.label-group-toggle {
    display: flex;
    flex: 1;
    align-items: center;
    min-width: 0;
    min-height: 35px;
    padding: 0 12px;
    border: 0;
    background: transparent;
    color: inherit;
    cursor: pointer;
    font: inherit;
    text-align: left;
}

.label-group-toggle.active {
    border-left: 3px solid var(--nav-side-active-border-color);
    background-color: var(--nav-side-selected-bg-color);
}

.label-group-toggle .fa {
    width: 12px;
    margin-right: 7px;
}

.label-group-contents > li {
    display: flex;
    align-items: center;
    min-height: 28px;
    padding: 0 10px 0 30px;
    border-bottom: 1px solid var(--nav-side-bg-color);
    background: var(--nav-side-sub-bg-color);
}

.label-group-contents > .label-group-tree > ul > .label-group-node > .label-group-header .label-group-toggle {
    padding-left: 30px;
}

.study-count {
    margin-left: auto;
    padding-right: 8px;
}

.label-icon {
    width: 15px;
    margin-right: 5px;
}
</style>

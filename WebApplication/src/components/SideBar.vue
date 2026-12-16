<script>

import UploadHandler from "./UploadHandler.vue"
import JobsSideList from "./JobsSideList.vue";
import LanguagePicker from "./LanguagePicker.vue";
import LabelGroupTree from "./LabelGroupTree.vue";
import { mapState, mapGetters } from "vuex"
import { orthancApiUrl, oe2ApiUrl } from "../globalConfigurations";
import api from "../orthancApi"
import SourceType from "../helpers/source-type";


export default {
    props: [],
    emits: [],
    data() {
        return {
            // selectedModality: null,
            modalitiesEchoStatus: {},
            modalitiesEchoError: {},
            modalitiesEchoRequestId: {},
            dicomModalitiesGroupsCollapsed: {},
            modalitySearchTerm: '',
            labelsStudyCount: {},
            labelGroupStudyCount: {},
            labelGroupsCollapsed: {},
            labelSearchTerm: '',
            labelsRefreshing: false,
            noLabelsStudyCount: null
        };
    },
    computed: {
        ...mapState({
            uiOptions: state => state.configuration.uiOptions,
            userProfile: state => state.configuration.userProfile,
            system: state => state.configuration.system,
            queryableDicomModalities: state => state.configuration.queryableDicomModalities,
            dicomModalitiesLoaded: state => state.configuration.dicomModalitiesLoaded,
            queryableDicomWebServers: state => state.configuration.queryableDicomWebServers,
            studiesIds: state => state.studies.studiesIds,
            statistics: state => state.studies.statistics,
            labelFilters: state => state.studies.labelFilters,
            labelsContraint: state => state.studies.labelsContraint,
            jobs: state => state.jobs.jobsIds,
            allLabels: state => state.labels.allLabels,
            canShowStudiesWithoutLabels: state => state.labels.canShowStudiesWithoutLabels,
            hasCustomLogo: state => state.configuration.hasCustomLogo,
            configuration: state => state.configuration,
            studiesSourceType: state => state.studies.sourceType,
            studiesRemoteSource: state => state.studies.remoteSource,
            hasExtendedFind: state => state.configuration.hasExtendedFind,
            installedPlugins: state => state.configuration.installedPlugins
        }),
        customLogoUrl() {
            if (this.hasCustomLogo && this.configuration.customLogoUrl) {
                return this.configuration.customLogoUrl;
            } else {
                return "./customizable/custom-logo";
            }
        },
        hasQueryableDicomWebServers() {
            return this.uiOptions.EnableDicomWebServers &&  this.queryableDicomWebServers.length > 0;
        },
        hasQueryableDicomModalities() {
            return this.uiOptions.EnableDicomModalities && Object.keys(this.queryableDicomModalities).length > 0;
        },
        hasDicomModalitiesMenu() {
            return this.uiOptions.EnableDicomModalities &&
                (!this.dicomModalitiesLoaded || Object.keys(this.queryableDicomModalities).length > 0);
        },
        hasDicomModalitiesGroups() {
            return Array.isArray(this.uiOptions.DicomModalitiesGroups) &&
                this.uiOptions.DicomModalitiesGroups.length > 0;
        },
        dicomModalitiesGroups() {
            if (!this.hasDicomModalitiesGroups) {
                return [];
            }

            const knownModalities = new Set(Object.keys(this.queryableDicomModalities));
            const assignedModalities = new Set();

            return this.uiOptions.DicomModalitiesGroups.map((group, index) => {
                const name = typeof group?.Name === 'string' && group.Name.trim() !== '' ?
                    group.Name : `Group ${index + 1}`;
                const configuredModalities = Array.isArray(group?.Modalities) ? group.Modalities : [];
                const modalities = configuredModalities.filter((modality) => {
                    if (typeof modality !== 'string' || !knownModalities.has(modality) || assignedModalities.has(modality)) {
                        return false;
                    }

                    assignedModalities.add(modality);
                    return true;
                });

                return {
                    id: `dicom-modalities-group-${index}`,
                    name: name,
                    modalities: modalities,
                    // Grouped lists are collapsed by default.  Set Collapsed to
                    // false explicitly when a group should be initially open.
                    collapsed: group?.Collapsed !== false,
                    icon: typeof group?.Icon === 'string' ? group.Icon : 'fa-folder'
                };
            }).filter((group) => group.modalities.length > 0);
        },
        unclassifiedDicomModalities() {
            if (!this.hasDicomModalitiesGroups) {
                return [];
            }

            const assignedModalities = new Set(this.dicomModalitiesGroups.flatMap((group) => group.modalities));
            return Object.keys(this.queryableDicomModalities).filter((modality) => !assignedModalities.has(modality));
        },
        unclassifiedDicomModalitiesGroup() {
            const configuration = this.uiOptions.DicomModalitiesUnclassifiedGroup;
            return {
                id: 'dicom-modalities-unclassified',
                name: typeof configuration?.Name === 'string' && configuration.Name.trim() !== '' ?
                    configuration.Name : 'Other remote modalities',
                collapsed: configuration?.Collapsed !== false,
                modalities: this.unclassifiedDicomModalities,
                icon: typeof configuration?.Icon === 'string' ? configuration.Icon : 'fa-folder'
            };
        },
        labelsGrouping() {
            return this.uiOptions.LabelsGrouping || {};
        },
        hasLabelsGrouping() {
            return this.labelsGrouping.Enabled === true;
        },
        labelGroupingSeparator() {
            return typeof this.labelsGrouping.Separator === 'string' && this.labelsGrouping.Separator.length > 0 ?
                this.labelsGrouping.Separator : '-';
        },
        labelGroupTree() {
            if (!this.hasLabelsGrouping) {
                return [];
            }

            return this.buildLabelTree(this.allLabels);
        },
        filteredLabelGroupTree() {
            return this.filterLabelTree(this.labelGroupTree);
        },
        unclassifiedLabelsGroup() {
            const configuration = this.labelsGrouping.UnclassifiedGroup || {};
            const groupedRootLabels = new Set(this.labelGroupTree
                .filter((group) => group.exactLabel)
                .map((group) => group.exactLabel));
            const labels = this.allLabels.filter((label) =>
                typeof label === 'string' && !label.includes(this.labelGroupingSeparator) &&
                !groupedRootLabels.has(label));
            return {
                id: 'label-group-unclassified',
                countKey: 'label-group:unclassified',
                name: typeof configuration.Name === 'string' && configuration.Name.trim() !== '' ?
                    configuration.Name : 'Other labels',
                labels: labels,
                collapsed: configuration.Collapsed !== false,
                icon: typeof configuration.Icon === 'string' ? configuration.Icon : 'fa-tags'
            };
        },
        filteredUnclassifiedLabels() {
            const term = this.labelSearchTerm.trim().toLowerCase();
            if (term === '') {
                return this.unclassifiedLabelsGroup.labels;
            }
            return this.unclassifiedLabelsGroup.labels.filter((label) => label.toLowerCase().includes(term));
        },
        labelsCountEnabled() {
            return this.hasExtendedFind && this.uiOptions.EnableLabelsCount;
        },
        hasAccessToSettings() {
            return this.uiOptions.EnableSettings;
        },
        hasAccessToInboxLinks() {
            return this.uiOptions.EnableInboxLinks;
        },
        hasAccessToWorklists() {
            return "orthanc-worklists" in this.installedPlugins && this.installedPlugins["orthanc-worklists"].Enabled && this.uiOptions.EnableWorklists;
        },
        hasAccessToAllJobs() {
            return this.uiOptions.EnableJobsList;
        },
        hasAccessToSettingsLabelsAndPermissions() {
            return this.hasAccessToSettings && this.uiOptions.EnablePermissionsEdition;
        },
        hasJobs() {
            return this.jobs.length > 0;
        },
        hasLogout() {
            return window.keycloak !== undefined;
        },
        hasUserProfile() {
            return this.userProfile != null && this.userProfile.name;
        },
        displayedStudyCount() {
            if (this.studiesSourceType == SourceType.LOCAL_ORTHANC) {
                return this.studiesIds.length;
            } else {
                return "-";
            }
        },
        orthancApiUrl() {
            return orthancApiUrl;
        },
    },
    methods: {
        buildLabelTree(labels) {
            const separator = this.labelGroupingSeparator;
            const configuredNodes = this.labelsGrouping.Nodes || {};
            const defaultCollapsed = this.labelsGrouping.DefaultCollapsed !== false;
            const configuredDepth = Number.parseInt(this.labelsGrouping.MaxLevels, 10);
            const maxLevels = Number.isInteger(configuredDepth) && configuredDepth > 0 ? configuredDepth : 3;
            const roots = new Map();

            const createNode = (path, segment) => ({
                id: `label-group-${path}`,
                countKey: `label-group:${path}`,
                path: path,
                segment: segment,
                labels: new Set(),
                exactLabel: null,
                children: new Map()
            });

            for (const label of labels) {
                if (typeof label !== 'string' || !label.includes(separator)) {
                    continue;
                }

                let parts = label.split(separator).filter((part) => part.length > 0);
                if (parts.length < 2) {
                    continue;
                }
                if (parts.length > maxLevels) {
                    parts = [...parts.slice(0, maxLevels - 1), parts.slice(maxLevels - 1).join(separator)];
                }

                let nodes = roots;
                const pathParts = [];
                for (const part of parts) {
                    pathParts.push(part);
                    const path = pathParts.join(separator);
                    if (!nodes.has(path)) {
                        nodes.set(path, createNode(path, part));
                    }
                    const node = nodes.get(path);
                    node.labels.add(label);
                    if (label === path) {
                        node.exactLabel = label;
                    }
                    nodes = node.children;
                }
            }

            // A direct label such as "COG" belongs to the COG branch when
            // labels such as "COG-study" exist.  Do not duplicate it in the
            // generic group for labels without the configured separator.
            for (const label of labels) {
                if (typeof label !== 'string' || label.includes(separator) || !roots.has(label)) {
                    continue;
                }

                const node = roots.get(label);
                node.labels.add(label);
                node.exactLabel = label;
            }

            const finalize = (node) => {
                const configuration = configuredNodes[node.path] || {};
                const children = Array.from(node.children.values()).map(finalize).sort((a, b) =>
                    a.order - b.order || a.name.localeCompare(b.name));
                return {
                    id: node.id,
                    countKey: node.countKey,
                    path: node.path,
                    name: typeof configuration.Name === 'string' && configuration.Name.trim() !== '' ?
                        configuration.Name : node.segment,
                    icon: typeof configuration.Icon === 'string' ? configuration.Icon : 'fa-folder',
                    order: Number.isFinite(configuration.Order) ? configuration.Order : 1000,
                    collapsed: typeof configuration.Collapsed === 'boolean' ? configuration.Collapsed : defaultCollapsed,
                    labels: Array.from(node.labels),
                    exactLabel: node.exactLabel,
                    children: children
                };
            };

            return Array.from(roots.values()).map(finalize).sort((a, b) =>
                a.order - b.order || a.name.localeCompare(b.name));
        },
        filterLabelTree(nodes) {
            const term = this.labelSearchTerm.trim().toLowerCase();
            if (term === '') {
                return nodes;
            }

            const filterNode = (node) => {
                const nodeMatches = node.name.toLowerCase().includes(term) ||
                    node.path.toLowerCase().includes(term) ||
                    (node.exactLabel && node.exactLabel.toLowerCase().includes(term));
                const children = node.children.map(filterNode).filter((child) => child !== null);
                if (!nodeMatches && children.length === 0) {
                    return null;
                }
                return { ...node, children: nodeMatches ? node.children : children };
            };

            return nodes.map(filterNode).filter((node) => node !== null);
        },
        isLabelGroupCollapsed(group) {
            return this.labelGroupsCollapsed[group.id] ?? group.collapsed;
        },
        async setLabelGroupCollapsed(group, collapsed) {
            this.labelGroupsCollapsed[group.id] = collapsed;
            if (!collapsed) {
                await this.loadLabelGroupCount(group);
                if (group.exactLabel) {
                    await this.loadSingleLabelCount(group.exactLabel);
                }
                await Promise.all(group.children.map((child) => this.loadLabelGroupCount(child)));
            }
        },
        async loadLabelGroupCount(group, force = false) {
            if (!this.labelsCountEnabled || !group || group.labels.length === 0) {
                return;
            }
            if (!force && this.labelGroupStudyCount[group.countKey] !== undefined) {
                return;
            }
            this.labelGroupStudyCount[group.countKey] = null;
            try {
                this.labelGroupStudyCount[group.countKey] = await api.getLabelsStudyCount(group.labels, 'Any');
            } catch (error) {
                console.warn('can not count studies for label group', group.path || group.name, error);
                this.labelGroupStudyCount[group.countKey] = '-';
            }
        },
        async loadSingleLabelCount(label, force = false) {
            if (!this.labelsCountEnabled || !label || (!force && this.labelsStudyCount[label] !== undefined)) {
                return;
            }
            this.labelsStudyCount[label] = null;
            try {
                this.labelsStudyCount[label] = await api.getLabelStudyCount(label);
            } catch (error) {
                console.warn('can not count studies for label', label, error);
                this.labelsStudyCount[label] = '-';
            }
        },
        async refreshLabels() {
            this.labelsRefreshing = true;
            try {
                await this.$store.dispatch('labels/refresh');
                this.labelsStudyCount = {};
                this.labelGroupStudyCount = {};
                this.noLabelsStudyCount = null;
                await this.loadLabelsCount(true);
            } finally {
                this.labelsRefreshing = false;
            }
        },
        async ensureDicomModalitiesLoaded(force = false) {
            await this.$store.dispatch('configuration/loadDicomModalities', { force: force });
        },
        async onDicomModalitiesShown() {
            await this.ensureDicomModalitiesLoaded();
            if (!this.hasDicomModalitiesGroups) {
                this.checkModalitiesEcho(Object.keys(this.queryableDicomModalities));
            }
        },
        async refreshDicomModalities() {
            await this.ensureDicomModalitiesLoaded(true);
        },
        isSelectedModality(modality) {
            return this.studiesSourceType == SourceType.REMOTE_DICOM && this.studiesRemoteSource == modality;
        },
        isSelectedDicomWebServer(server) {
            return this.studiesSourceType == SourceType.REMOTE_DICOM_WEB && this.studiesRemoteSource == server;
        },
        isEchoRunning(modality) {
            return this.modalitiesEchoStatus[modality] === null;
        },
        isEchoSuccess(modality) {
            return this.modalitiesEchoStatus[modality] === true;
        },
        isEchoFailure(modality) {
            return this.modalitiesEchoStatus[modality] === false;
        },
        modalityDisplayName(modality) {
            const displayNames = this.uiOptions.DicomModalitiesDisplayNames;
            return typeof displayNames?.[modality] === 'string' && displayNames[modality].trim() !== '' ?
                displayNames[modality] : modality;
        },
        modalityTooltip(modality) {
            const configuration = this.queryableDicomModalities[modality] || {};
            const lines = [
                `ID: ${modality}`,
                `AET: ${configuration.AET || 'not configured'}`,
                `Address: ${configuration.Host || 'not configured'}${configuration.Port ? `:${configuration.Port}` : ''}`
            ];

            if (this.isEchoRunning(modality)) {
                lines.push('C-ECHO: checking connectivity');
            } else if (this.isEchoSuccess(modality)) {
                lines.push('C-ECHO: succeeded');
            } else if (this.isEchoFailure(modality)) {
                lines.push(`C-ECHO: failed${this.modalitiesEchoError[modality] ? ` (${this.modalitiesEchoError[modality]})` : ''}`);
            }

            return lines.join('\n');
        },
        filterModalities(modalities) {
            const term = this.modalitySearchTerm.trim().toLowerCase();
            if (term === '') {
                return modalities;
            }

            return modalities.filter((modality) =>
                modality.toLowerCase().includes(term) ||
                this.modalityDisplayName(modality).toLowerCase().includes(term));
        },
        groupConnectivitySummary(group) {
            const checked = group.modalities.filter((modality) => this.modalitiesEchoStatus[modality] !== undefined);
            if (checked.length === 0) {
                return '';
            }

            const successful = checked.filter((modality) => this.isEchoSuccess(modality)).length;
            return `${successful}/${group.modalities.length}`;
        },
        isDicomModalitiesGroupCollapsed(group) {
            return this.dicomModalitiesGroupsCollapsed[group.id] ?? group.collapsed;
        },
        setDicomModalitiesGroupCollapsed(group, collapsed) {
            this.dicomModalitiesGroupsCollapsed[group.id] = collapsed;
            if (!collapsed) {
                this.checkModalitiesEcho(group.modalities);
            }
        },
        checkModalitiesEcho(modalities) {
            if (!Array.isArray(modalities)) {
                return;
            }

            for (const modality of modalities) {
                const requestId = (this.modalitiesEchoRequestId[modality] || 0) + 1;
                this.modalitiesEchoRequestId[modality] = requestId;
                this.modalitiesEchoStatus[modality] = null;
                delete this.modalitiesEchoError[modality];
                api.remoteModalityEcho(modality).then(() => {
                    if (this.modalitiesEchoRequestId[modality] === requestId) {
                        this.modalitiesEchoStatus[modality] = true;
                    }
                }).catch((error) => {
                    if (this.modalitiesEchoRequestId[modality] === requestId) {
                        const response = error?.response?.data;
                        this.modalitiesEchoStatus[modality] = false;
                        this.modalitiesEchoError[modality] =
                            (typeof response === 'string' ? response : response?.Details || response?.Message) ||
                            error?.message || 'connection failed';
                    }
                });
            }
        },
        async selectLabel(label) {
            this.$router.push({ name: 'local-studies-list', query: { 'labels': label } });
        },
        async selectLabelGroup(group) {
            if (!group || !Array.isArray(group.labels) || group.labels.length === 0) {
                return;
            }

            this.$router.push({
                name: 'local-studies-list',
                query: {
                    'labels': group.labels.join(','),
                    'labels-constraint': 'Any'
                }
            });
        },
        async selectWithoutLabels() {
            this.$router.push({ name: 'local-studies-list', query: { 'without-labels': true } });
        },
        isSelectedLabel(label) {
            return this.labelsContraint != 'None' && this.labelFilters.includes(label);
        },
        isSelectedLabelGroup(group) {
            if (!group || !Array.isArray(group.labels) || this.labelsContraint !== 'Any' ||
                this.labelFilters.length !== group.labels.length) {
                return false;
            }

            return group.labels.every((label) => this.labelFilters.includes(label));
        },
        isSelectedWithoutLabels() {
            return this.labelsContraint == 'None' && this.labelFilters.length == 0;
        },
        logout(event) {
            event.preventDefault();
            let logoutOptions = {
                "redirectUri": window.location.href
            }
            window.keycloak.logout(logoutOptions).then((success) => {
                console.log("logout success", success);
            }).catch((error) => {
                console.error("logout failed", error);
            })
        },
        changePassword(event) {
            event.preventDefault();
            window.keycloak.login({ action: "UPDATE_PASSWORD" }).then((success) => {
                console.log("login for password change success", success);
            }).catch((error) => {
                console.error("login for password change failed", error);
            })
        },
        async loadLabelsCount(force = false) {
            if (!this.labelsCountEnabled) {
                return;
            }

            if (this.hasLabelsGrouping) {
                await Promise.all(this.labelGroupTree.map((group) => this.loadLabelGroupCount(group, force)));
                if (this.unclassifiedLabelsGroup.labels.length > 0) {
                    await this.loadLabelGroupCount(this.unclassifiedLabelsGroup, force);
                }
            } else {
                await Promise.all(this.allLabels.map((label) => this.loadSingleLabelCount(label, force)));
            }

            if (this.canShowStudiesWithoutLabels && (force || this.noLabelsStudyCount == null)) {
                this.noLabelsStudyCount = await api.getLabelStudyCount(null);
            }
        }
    },
    watch: {
        allLabels(newValue, oldValue) {
            this.loadLabelsCount();
        }
    },
    mounted() {
        this.loadLabelsCount();
        if (this.$refs['modalities-collapsible']) {
            this.$refs['modalities-collapsible'].addEventListener('show.bs.collapse', () => this.onDicomModalitiesShown());
        }
    },
    components: { UploadHandler, JobsSideList, LanguagePicker, LabelGroupTree },
}
</script>
<template>
    <div class="nav-side-menu">
        <div class="nav-side-content">
            <div v-if="!hasCustomLogo">
                <img class="orthanc-logo" src="../assets/images/orthanc.png" />
            </div>
            <div v-if="hasCustomLogo">
                <img class="custom-logo" :src="customLogoUrl" />
            </div>
            <div v-if="hasCustomLogo">
                <p class="powered-by-orthanc">
                    powered by
                    <img src="../assets/images/orthanc.png" />
                </p>
            </div>
            <div v-if="uiOptions.ShowOrthancName" class="orthanc-name">
                <p>{{ system.Name }}</p>
            </div>
            <div class="menu-list">
                <ul id="menu-content" class="menu-content collapse out">
                    <li class="d-flex align-items-center fix-router-link">
                        <router-link class="router-link" to="/">
                            <i class="fa fa-x-ray fa-lg menu-icon"></i>{{ $t('local_studies') }}
                            <span class="study-count ms-auto">{{ displayedStudyCount }} / {{ statistics.CountStudies
                                }}</span>
                        </router-link>
                    </li>
                    <ul v-if="allLabels.length > 0 || (hasLabelsGrouping && canShowStudiesWithoutLabels)" class="sub-menu" id="labels-list">
                        <li v-if="canShowStudiesWithoutLabels && !hasLabelsGrouping" key="without-label"
                            v-bind:class="{ 'active': isSelectedWithoutLabels() }" @click="selectWithoutLabels()">
                            {{ $t('labels.studies_without_labels') }}
                            <span v-if="labelsCountEnabled" class="study-count ms-auto">{{ noLabelsStudyCount }}</span>
                        </li>
                        <template v-if="hasLabelsGrouping">
                            <li class="labels-toolbar">
                                <input v-model="labelSearchTerm" type="search" class="form-control form-control-sm"
                                    placeholder="Search labels" aria-label="Search labels">
                                <button type="button" class="labels-refresh" title="Refresh labels and counts"
                                    :disabled="labelsRefreshing" @click="refreshLabels">
                                    <i class="fa fa-refresh" :class="{ 'fa-spin': labelsRefreshing }"></i>
                                </button>
                            </li>
                            <li v-if="canShowStudiesWithoutLabels" class="label-group-node label-group-node-without-label">
                                <div class="label-group-header">
                                    <button class="label-group-toggle" type="button"
                                        :class="{ 'active': isSelectedWithoutLabels() }" @click="selectWithoutLabels">
                                        <i class="fa fa-ban"></i>{{ $t('labels.studies_without_labels') }}
                                    </button>
                                    <span v-if="labelsCountEnabled" class="study-count ms-auto">{{ noLabelsStudyCount }}</span>
                                </div>
                            </li>
                            <LabelGroupTree :nodes="filteredLabelGroupTree" :collapsed-nodes="labelGroupsCollapsed"
                                :group-study-count="labelGroupStudyCount" :label-study-count="labelsStudyCount"
                                :counts-enabled="labelsCountEnabled" :selected-label="isSelectedLabel"
                                :selected-group="isSelectedLabelGroup" @toggle="setLabelGroupCollapsed"
                                @select="selectLabel" @select-group="selectLabelGroup" />
                            <li v-if="filteredUnclassifiedLabels.length > 0" class="label-group-node">
                                <div class="label-group-header">
                                    <button class="label-group-toggle" type="button"
                                        :aria-expanded="!isLabelGroupCollapsed(unclassifiedLabelsGroup)"
                                        :class="{ 'active': isSelectedLabelGroup(unclassifiedLabelsGroup) }"
                                        @click="setLabelGroupCollapsed(unclassifiedLabelsGroup, !isLabelGroupCollapsed(unclassifiedLabelsGroup)); selectLabelGroup(unclassifiedLabelsGroup)">
                                        <i class="fa" :class="isLabelGroupCollapsed(unclassifiedLabelsGroup) ? 'fa-angle-right' : 'fa-angle-down'"></i>
                                        <i class="fa" :class="unclassifiedLabelsGroup.icon"></i>
                                        {{ unclassifiedLabelsGroup.name }}
                                    </button>
                                    <span v-if="labelsCountEnabled" class="study-count ms-auto">{{ labelGroupStudyCount[unclassifiedLabelsGroup.countKey] }}</span>
                                </div>
                                <ul v-show="!isLabelGroupCollapsed(unclassifiedLabelsGroup)" class="label-group-contents">
                                    <li v-for="label in filteredUnclassifiedLabels" :key="label"
                                        :class="{ 'active': isSelectedLabel(label) }" :title="label" @click="selectLabel(label)">
                                        <i class="fa fa-tag label-icon"></i>{{ label }}
                                        <span v-if="labelsCountEnabled" class="study-count ms-auto">{{ labelsStudyCount[label] }}</span>
                                    </li>
                                </ul>
                            </li>
                        </template>
                        <template v-else>
                            <li v-for="label in allLabels" :key="label" v-bind:class="{ 'active': isSelectedLabel(label) }"
                                @click="selectLabel(label)">
                                <i class="fa fa-tag label-icon"></i>
                                {{ label }}
                                <span v-if="labelsCountEnabled" class="study-count ms-auto">{{ labelsStudyCount[label] }}</span>
                            </li>
                        </template>
                    </ul>

                    <li v-if="uiOptions.EnableUpload" class="d-flex align-items-center" data-bs-toggle="collapse"
                        data-bs-target="#upload-handler">
                        <i class="fa fa-file-upload fa-lg menu-icon"></i>{{ $t('upload') }}
                        <span class="ms-auto"></span>
                    </li>
                    <div v-if="uiOptions.EnableUpload" class="collapse" id="upload-handler">
                        <UploadHandler :showStudyDetails="true" :singleUse="false" />
                    </div>

                    <li v-if="hasDicomModalitiesMenu" class="d-flex align-items-center" data-bs-toggle="collapse"
                        data-bs-target="#modalities-list">
                        <i class="fa fa-radiation fa-lg menu-icon"></i>{{ $t('dicom_modalities') }}
                        <span class="arrow ms-auto"></span>
                    </li>
                    <ul class="sub-menu collapse" id="modalities-list" ref="modalities-collapsible">
                        <li v-if="!dicomModalitiesLoaded" class="modalities-loading">
                            <span class="spinner-border spinner-border-sm"></span> Loading remote modalities
                        </li>
                        <template v-else-if="!hasDicomModalitiesGroups">
                            <li class="modalities-toolbar">
                                <button type="button" class="labels-refresh" title="Refresh remote modalities"
                                    @click="refreshDicomModalities"><i class="fa fa-refresh"></i></button>
                            </li>
                            <li v-for="modality of Object.keys(queryableDicomModalities)" :key="modality"
                                v-bind:class="{ 'active': this.isSelectedModality(modality) }">
                                <router-link class="router-link"
                                    :title="modalityTooltip(modality)"
                                    :to="{ path: '/filtered-studies', query: { 'source-type': 'dicom', 'remote-source': modality } }">
                                    {{ modalityDisplayName(modality) }}
                                </router-link>
                                <span v-if="this.isEchoRunning(modality)" class="ms-auto spinner-border spinner-border-sm"
                                    data-bs-toggle="tooltip" title="Checking connectivity"></span>
                                <span v-else-if="this.isEchoSuccess(modality)" class="ms-auto"><i
                                        class="bi bi-check2 text-success echo-status" data-bs-toggle="tooltip"
                                        title="C-Echo succeeded"></i></span>
                                <span v-else-if="this.isEchoFailure(modality)" class="ms-auto"><i class="bi bi-x-lg text-danger echo-status"
                                        data-bs-toggle="tooltip" title="C-Echo failed"></i></span>
                            </li>
                        </template>
                        <template v-else>
                            <li class="dicom-modalities-search modalities-toolbar">
                                <input v-model="modalitySearchTerm" type="search" class="form-control form-control-sm"
                                    placeholder="Search remote modalities" aria-label="Search remote modalities">
                                <button type="button" class="labels-refresh" title="Refresh remote modalities"
                                    @click="refreshDicomModalities"><i class="fa fa-refresh"></i></button>
                            </li>
                            <li v-for="group in dicomModalitiesGroups" v-show="filterModalities(group.modalities).length > 0"
                                :key="group.id" class="dicom-modalities-group">
                                <div class="dicom-modalities-group-header">
                                    <button class="dicom-modalities-group-toggle" type="button"
                                        :aria-expanded="!isDicomModalitiesGroupCollapsed(group)"
                                        @click="setDicomModalitiesGroupCollapsed(group, !isDicomModalitiesGroupCollapsed(group))">
                                        <i class="fa" :class="isDicomModalitiesGroupCollapsed(group) ? 'fa-angle-right' : 'fa-angle-down'"></i>
                                        <i class="fa group-icon" :class="group.icon"></i>{{ group.name }}
                                    </button>
                                    <span class="group-connectivity" :title="groupConnectivitySummary(group) ? 'Reachable modalities / group total' : 'Not checked yet'">{{ groupConnectivitySummary(group) }}</span>
                                    <button class="dicom-modalities-group-refresh" type="button" title="Check group connectivity"
                                        @click.stop="checkModalitiesEcho(group.modalities)"><i class="fa fa-refresh"></i></button>
                                </div>
                                <ul v-show="!isDicomModalitiesGroupCollapsed(group)" class="dicom-modalities-group-items">
                                    <li v-for="modality in filterModalities(group.modalities)" :key="modality"
                                        v-bind:class="{ 'active': this.isSelectedModality(modality) }">
                                        <router-link class="router-link"
                                            :title="modalityTooltip(modality)"
                                            :to="{ path: '/filtered-studies', query: { 'source-type': 'dicom', 'remote-source': modality } }">
                                            {{ modalityDisplayName(modality) }}
                                        </router-link>
                                        <span v-if="this.isEchoRunning(modality)" class="ms-auto spinner-border spinner-border-sm"
                                            data-bs-toggle="tooltip" title="Checking connectivity"></span>
                                        <span v-else-if="this.isEchoSuccess(modality)" class="ms-auto"><i
                                                class="bi bi-check2 text-success echo-status" data-bs-toggle="tooltip"
                                                title="C-Echo succeeded"></i></span>
                                        <span v-else-if="this.isEchoFailure(modality)" class="ms-auto"><i class="bi bi-x-lg text-danger echo-status"
                                                data-bs-toggle="tooltip" title="C-Echo failed"></i></span>
                                    </li>
                                </ul>
                            </li>
                            <li v-if="filterModalities(unclassifiedDicomModalities).length > 0" class="dicom-modalities-group">
                                <div class="dicom-modalities-group-header">
                                    <button class="dicom-modalities-group-toggle" type="button"
                                        :aria-expanded="!isDicomModalitiesGroupCollapsed(unclassifiedDicomModalitiesGroup)"
                                        @click="setDicomModalitiesGroupCollapsed(unclassifiedDicomModalitiesGroup, !isDicomModalitiesGroupCollapsed(unclassifiedDicomModalitiesGroup))">
                                        <i class="fa" :class="isDicomModalitiesGroupCollapsed(unclassifiedDicomModalitiesGroup) ? 'fa-angle-right' : 'fa-angle-down'"></i>
                                        <i class="fa group-icon" :class="unclassifiedDicomModalitiesGroup.icon"></i>{{ unclassifiedDicomModalitiesGroup.name }}
                                    </button>
                                    <span class="group-connectivity" :title="groupConnectivitySummary(unclassifiedDicomModalitiesGroup) ? 'Reachable modalities / group total' : 'Not checked yet'">{{ groupConnectivitySummary(unclassifiedDicomModalitiesGroup) }}</span>
                                    <button class="dicom-modalities-group-refresh" type="button" title="Check group connectivity"
                                        @click.stop="checkModalitiesEcho(unclassifiedDicomModalitiesGroup.modalities)"><i class="fa fa-refresh"></i></button>
                                </div>
                                <ul v-show="!isDicomModalitiesGroupCollapsed(unclassifiedDicomModalitiesGroup)" class="dicom-modalities-group-items">
                                    <li v-for="modality in filterModalities(unclassifiedDicomModalities)" :key="modality"
                                        v-bind:class="{ 'active': this.isSelectedModality(modality) }">
                                        <router-link class="router-link"
                                            :title="modalityTooltip(modality)"
                                            :to="{ path: '/filtered-studies', query: { 'source-type': 'dicom', 'remote-source': modality } }">
                                            {{ modalityDisplayName(modality) }}
                                        </router-link>
                                        <span v-if="this.isEchoRunning(modality)" class="ms-auto spinner-border spinner-border-sm"
                                            data-bs-toggle="tooltip" title="Checking connectivity"></span>
                                        <span v-else-if="this.isEchoSuccess(modality)" class="ms-auto"><i
                                                class="bi bi-check2 text-success echo-status" data-bs-toggle="tooltip"
                                                title="C-Echo succeeded"></i></span>
                                        <span v-else-if="this.isEchoFailure(modality)" class="ms-auto"><i class="bi bi-x-lg text-danger echo-status"
                                                data-bs-toggle="tooltip" title="C-Echo failed"></i></span>
                                    </li>
                                </ul>
                            </li>
                        </template>
                    </ul>

                    <li v-if="hasQueryableDicomWebServers" class="d-flex align-items-center" data-bs-toggle="collapse"
                        data-bs-target="#dicomweb-servers-list">
                        <i class="fa fa-globe fa-lg menu-icon"></i>{{ $t('dicom_web_servers') }}
                        <span class="arrow ms-auto"></span>
                    </li>
                    <ul class="sub-menu collapse" id="dicomweb-servers-list">
                        <li v-for="server in queryableDicomWebServers" :key="server"
                            v-bind:class="{ 'active': this.isSelectedDicomWebServer(server) }">
                            <router-link class="router-link"
                                :to="{ path: '/filtered-studies', query: { 'source-type': 'dicom-web', 'remote-source': server } }">
                                {{ server }}
                            </router-link>
                        </li>
                    </ul>
                    <li v-if="hasAccessToWorklists" class="d-flex align-items-center fix-router-link">
                        <router-link class="router-link" to="/worklists">
                            <i class="fa fa-list fa-lg menu-icon"></i>{{ $t('worklists.side_bar_title') }}
                        </router-link>
                    </li>
                    <li v-if="hasAccessToAllJobs" class="d-flex align-items-center fix-router-link">
                        <router-link class="router-link" to="/jobs">
                            <i class="fa fa-bars-progress fa-lg menu-icon"></i>{{ $t('jobs.side_bar_title') }}
                        </router-link>
                    </li>

                    <li v-if="hasAccessToInboxLinks" class="d-flex align-items-center fix-router-link">
                        <router-link class="router-link" to="/create-inbox-links" id="inbox-links-side-menu">
                            <i class="fa fa-cloud-arrow-up fa-lg menu-icon"></i>{{ $t('inbox_links.title') }}
                        </router-link>
                    </li>

                    <li v-if="hasAccessToSettings" class="d-flex align-items-center" data-bs-toggle="collapse"
                        data-bs-target="#settings-list">
                        <i class="fa fa-cogs fa-lg menu-icon"></i>{{ $t('settings.title') }}
                        <span class="arrow ms-auto"></span>
                    </li>
                    <ul class="sub-menu collapse" id="settings-list">
                        <li>
                            <router-link class="router-link" to="/settings">{{ $t('settings.system_info')
                                }}</router-link>
                        </li>
                        <li>
                            <router-link class="router-link" to="/settings-metrics">{{ $t('settings.metrics')
                                }}</router-link>
                        </li>
                        <li v-if="hasAccessToSettingsLabelsAndPermissions">
                            <router-link class="router-link" to="/settings-labels">{{
                                $t('settings.available_labels_title') }}</router-link>
                        </li>
                        <li v-if="hasAccessToSettingsLabelsAndPermissions">
                            <router-link class="router-link" to="/settings-permissions">{{ $t('settings.permissions')
                                }}</router-link>
                        </li>
                    </ul>

                    <li v-if="uiOptions.EnableAuditLogs" class="d-flex align-items-center fix-router-link">
                        <router-link class="router-link" to="/audit-logs">
                            <i class="fa fa-solid fa-table-list menu-icon"></i>{{ $t('audit_logs.side_bar_title') }}
                        </router-link>
                    </li>

                    <li v-if="uiOptions.EnableLinkToLegacyUi" class="d-flex align-items-center fix-router-link">
                        <a v-bind:href="this.orthancApiUrl + 'app/explorer.html'">
                            <i class="fa fa-solid fa-backward fa-lg menu-icon"></i>{{ $t('legacy_ui') }}
                        </a><span class="ms-auto"></span>
                    </li>
                    <li v-if="hasLogout" class="d-flex align-items-center" data-bs-toggle="collapse"
                        data-bs-target="#profile-list">
                        <i class="fa fa-user fa-lg menu-icon"></i><span v-if="hasUserProfile">{{ userProfile.name
                            }}</span><span v-if="!hasUserProfile">{{ $t('profile') }}</span>
                        <span class="arrow ms-auto"></span>
                    </li>
                    <ul class="sub-menu collapse" id="profile-list" ref="profile-collapsible">
                        <li v-if="uiOptions.EnableChangePassword" class="d-flex align-items-center fix-router-link">
                            <a v-bind:href="'#'" @click="changePassword($event)">
                                <i class="fa fa-solid fa-key fa-lg menu-icon"></i>{{ $t('change_password') }}
                            </a><span class="ms-auto"></span>
                        </li>
                        <li v-if="hasLogout" class="d-flex align-items-center fix-router-link">
                            <a v-bind:href="'#'" @click="logout($event)">
                                <i class="fa fa-solid fa-arrow-right-from-bracket fa-lg menu-icon"></i>{{ $t('logout')
                                }}
                            </a><span class="ms-auto"></span>
                        </li>
                    </ul>
                    <li v-if="hasJobs" class="d-flex align-items-center">
                        <a href="#">
                            <i class="fa fa-solid fa-bars-progress fa-lg menu-icon"></i>{{ $t('my_jobs') }}
                        </a><span class="ms-auto"></span>
                    </li>
                    <div v-if="hasJobs" class="collapse show" id="jobs-list">
                        <JobsSideList />
                    </div>
                </ul>
            </div>
            <div class="bottom-side-bar">
                <div class="bottom-side-bar-button">
                    <LanguagePicker />
                </div>
            </div>
        </div>
    </div>
</template>
<style scoped>
.router-link {
    width: 100%;
    text-align: left;
}

.fix-router-link {
    margin-left: -20px !important;
}

.echo-status {
    font-size: 17px;
}

.orthanc-name {
    border-bottom-width: 1px;
    border-bottom-style: solid;
    font-size: 1rem;
    margin-bottom: 0.3rem;
}

.orthanc-name p {
    margin-bottom: 0.3rem;
    font-weight: 500;
}

.orthanc-logo {
    filter: brightness(50);
    height: 48px;
}

.powered-by-orthanc>img {
    filter: brightness(50);
    max-width: 50%;
    height: auto;
}

.custom-logo {
    padding: 4px;
    max-width: 90%;
    height: auto;
}

.nav-side-menu {
    font-family: verdana;
    font-size: 12px;
    font-weight: 200;
    background-color: var(--nav-side-bg-color);
    color: var(--nav-side-color);
}

.nav-side-content {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.bottom-side-bar {
    flex: 1;
    align-self: flex-end;
    width: 100%;
    position: relative;
    min-height: 5rem;
}

.bottom-side-bar-button {
    /* for the language picker */
    position: absolute;
    bottom: 1rem;
    width: 100%;
    height: 3rem;
}

.nav-side-menu ul,
.nav-side-menu li {
    list-style: none;
    padding: 0px;
    margin: 0px;
    line-height: 35px;
    cursor: pointer;
}

.nav-side-menu ul :not(collapsed) .arrow:before,
.nav-side-menu li :not(collapsed) .arrow:before {
    font-family: "Font Awesome\ 5 Free";
    font-weight: 900;
    content: "\f0d7";
    display: inline-block;
    padding-left: 10px;
    padding-right: 10px;
    vertical-align: middle;
    float: right;
}

.nav-side-menu li .study-count {
    padding-right: 0px;
    float: right;
}

.nav-side-menu ul .active,
.nav-side-menu li .active {
    border-left: 3px solid var(--nav-side-active-border-color);
    background-color: var(--nav-side-selected-bg-color);
}

.nav-side-menu ul .sub-menu li.active,
.nav-side-menu li .sub-menu li.active {
    color: var(--nav-side-submenu-color);
    background-color: var(--nav-side-selected-bg-color);
}

.nav-side-menu ul .sub-menu li.active a,
.nav-side-menu li .sub-menu li.active a {
    color: var(--nav-side-submenu-color);
}

.nav-side-menu ul .sub-menu li,
.nav-side-menu li .sub-menu li {
    display: flex;
    background-color: var(--nav-side-sub-bg-color);
    border: none;
    line-height: 28px;
    border-bottom: 1px solid var(--nav-side-bg-color);
    margin-left: 0px;
}

.nav-side-menu ul .sub-menu li:hover,
.nav-side-menu li .sub-menu li:hover {
    border-left: 3px solid var(--nav-side-active-border-color);
    background-color: var(--nav-side-selected-bg-color);
}

.nav-side-menu ul .sub-menu li:before,
.nav-side-menu li .sub-menu li:before {
    font-family: "Font Awesome\ 5 Free";
    font-weight: 900;
    content: " ";
    display: inline-block;
    padding-left: 20px;
    padding-right: 20px;
    vertical-align: middle;
}

.nav-side-menu li {
    margin-left: -10px;
    padding-left: 0px;
    border-left: 3px solid var(--nav-side-bg-color);
    border-bottom: 1px solid var(--nav-side-bg-color);
}

.nav-side-menu li a {
    text-decoration: none;
    color: var(--nav-side-color);
}

.nav-side-menu li a i {
    padding-left: 10px;
    width: 20px;
    padding-right: 20px;
}

.nav-side-menu li:hover {
    border-left: 3px solid var(--nav-side-active-border-color);
    background-color: var(--nav-side-selected-bg-color);
}

.nav-side-menu .menu-list .menu-content {
    display: block;
}

.nav-side-menu .menu-list .menu-content {
    display: block;
}

.menu-list {
    margin-left: 10px;
    margin-right: 10px;
    font-size: 14px;
}

.menu-icon {
    width: 20px;
    margin-right: 10px;
}

.label-icon {
    width: 15px;
    margin-right: 5px;
    line-height: 28px;
}

.labels-toolbar,
.modalities-toolbar {
    display: flex !important;
    align-items: center;
    justify-content: flex-end;
    gap: 6px;
    padding: 6px 8px !important;
}

.labels-toolbar:before,
.modalities-toolbar:before {
    display: none !important;
}

.labels-toolbar .form-control,
.modalities-toolbar .form-control {
    flex: 1;
    min-width: 0;
}

.labels-refresh {
    background: transparent;
    border: 0;
    color: inherit;
    cursor: pointer;
    padding: 2px 5px;
}

.labels-refresh:disabled {
    cursor: wait;
    opacity: 0.6;
}

.label-group-tree,
.label-group-contents {
    list-style: none;
    margin: 0;
    padding: 0;
}

.label-group-tree {
    display: block !important;
    width: 100%;
}

.label-group-tree > ul {
    margin: 0;
    padding: 0;
}

/* A tree is a structural list item.  It must not inherit the visual row
   height and the marker that regular sidebar items use. */
.nav-side-menu ul.sub-menu > li.label-group-tree,
.nav-side-menu ul.sub-menu > li.dicom-modalities-group,
.nav-side-menu ul#labels-list > li.label-group-node {
    min-height: 0;
    margin: 0 !important;
    padding: 0 !important;
    border: 0 !important;
    background: transparent !important;
    line-height: normal;
}

.nav-side-menu ul.sub-menu > li.label-group-tree:before,
.nav-side-menu ul.sub-menu > li.dicom-modalities-group:before,
.nav-side-menu ul#labels-list > li.label-group-node:before {
    display: none !important;
}

.label-group-node {
    display: block !important;
}

.label-group-header {
    background: var(--nav-side-sub-bg-color);
    display: flex;
    align-items: center;
    font-weight: 600;
    width: 100%;
}

.label-group-header:hover {
    background-color: var(--nav-side-selected-bg-color);
}

.label-group-toggle {
    background: transparent;
    border: 0;
    color: inherit;
    cursor: pointer;
    flex: 1;
    font: inherit;
    padding: 0 12px;
    text-align: left;
}

.label-group-toggle.active {
    border-left: 3px solid var(--nav-side-active-border-color);
    background-color: var(--nav-side-selected-bg-color);
}

.label-group-toggle .fa {
    margin-right: 8px;
    width: 8px;
}

.label-group-toggle .fa-folder,
.label-group-toggle .fa-tags {
    width: auto;
}

.label-group-contents > li:before {
    padding-left: 30px;
    padding-right: 10px;
}

.label-group-contents .label-group-contents > li:before {
    padding-left: 48px;
}

.modalities-loading {
    display: flex !important;
    align-items: center;
    gap: 8px;
    padding: 8px 12px !important;
}

.dicom-modalities-group {
    display: block !important;
}

.dicom-modalities-group-header {
    background: var(--nav-side-sub-bg-color);
    color: inherit;
    font: inherit;
    font-weight: 600;
    display: flex;
    align-items: center;
    width: 100%;
}

.dicom-modalities-group-header:hover {
    background-color: var(--nav-side-selected-bg-color);
}

.dicom-modalities-group-toggle,
.dicom-modalities-group-refresh {
    background: transparent;
    border: 0;
    color: inherit;
    cursor: pointer;
    font: inherit;
}

.dicom-modalities-group-toggle {
    flex: 1;
    padding: 0 0 0 12px;
    text-align: left;
}

.dicom-modalities-group-toggle .fa {
    margin-right: 8px;
    width: 8px;
}

.dicom-modalities-group-toggle .group-icon {
    width: auto;
}

.dicom-modalities-group-refresh {
    padding: 0 8px;
}

.group-connectivity {
    font-size: 11px;
    font-weight: normal;
    min-width: 26px;
    text-align: right;
}

.dicom-modalities-search {
    display: flex !important;
}

.dicom-modalities-search:before {
    display: none !important;
}

.dicom-modalities-group-items {
    margin: 0;
    padding: 0;
}

.nav-side-menu ul .sub-menu .dicom-modalities-group-items li:before {
    padding-left: 30px;
    padding-right: 10px;
}
</style>

## Harness Platform Chart

Helm chart for Harness Platform

![Version: 0.50.0](https://img.shields.io/badge/Version-0.50.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.16.1](https://img.shields.io/badge/AppVersion-1.16.1-informational?style=flat-square)

## Usage

Use the following dependency to add this chart repository to your Helm installation:

```
dependencies:
    - name: ccm
      repository: https://harness.github.io/helm-platform
      version: 0.50.0
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| access-control.config.ENV | string | `"SMP"` |  |
| access-control.config.ORGANIZATION_CLIENT_BASE_URL | string | `"http://resource-hierarchy-service:9009/"` |  |
| access-control.config.PROJECT_CLIENT_BASE_URL | string | `"http://resource-hierarchy-service:9009/"` |  |
| access-control.config.RHS_ENABLED | string | `"true"` |  |
| access-control.jfr.image.digest | string | `""` |  |
| access-control.jfr.image.registry | string | `"docker.io"` |  |
| access-control.jfr.image.repository | string | `"busybox"` |  |
| access-control.jfr.image.tag | string | `"1.37.0"` |  |
| access-control.postgresql.image.repository | string | `"harnesssecure/postgresql"` |  |
| access-control.postgresql.image.tag | string | `"16.16-bookworm"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.ACCOUNT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.APPSEC_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.CDE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.CE_NEXTGEN_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.CHAOS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.CODE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.DBOPS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.DEFAULT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.FEATURE_FLAG_CLIENT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.FF_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.FME_SERVICE_CLIENT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.GITOPS_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.HAR_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.IDP_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.NEXT_GEN_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.OPA_SERVICE_SECRET | string | `"jwtAuthSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.ORGANIZATION_CLIENT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.PIPELINE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.PROJECT_CLIENT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_GROUP_CLIENT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_GROUP_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.SECRET_CONNECTOR_SERVICE_SECRET | string | `"secretConnectorServiceSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.SEI_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.SERVICEACCOUNT_CLIENT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.SPICE_DB_SERVICE_AUTH_TOKEN | string | `"spiceDbAuthToken"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.TEMPLATE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.USER_CLIENT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].keys.USER_GROUP_CLIENT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| access-control.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| audit-event-streaming.jfr.image.digest | string | `""` |  |
| audit-event-streaming.jfr.image.registry | string | `"docker.io"` |  |
| audit-event-streaming.jfr.image.repository | string | `"busybox"` |  |
| audit-event-streaming.jfr.image.tag | string | `"1.37.0"` |  |
| audit-event-streaming.secrets.smpSharedKubernetesSecrets[0].keys.NEXT_GEN_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| audit-event-streaming.secrets.smpSharedKubernetesSecrets[0].keys.PLATFORM_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| audit-event-streaming.secrets.smpSharedKubernetesSecrets[0].keys.SECRET_CONNECTOR_SERVICE_SECRET | string | `"secretConnectorServiceSecret"` |  |
| audit-event-streaming.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| bootstrap.database.postgresInitJob.image.repository | string | `"harnesssecure/postgresql"` |  |
| bootstrap.database.postgresInitJob.image.tag | string | `"16.16-bookworm"` |  |
| bootstrap.database.postgresql.image.repository | string | `"harnesssecure/postgresql"` |  |
| bootstrap.database.postgresql.image.tag | string | `"16.16-bookworm"` |  |
| bootstrap.database.redis.initContainers.config_init.image.repository | string | `"harnesssecure/redis"` |  |
| bootstrap.database.redis.initContainers.config_init.image.tag | string | `"7.4.12"` |  |
| bootstrap.database.redis.redis.image.repository | string | `"harnesssecure/redis"` |  |
| bootstrap.database.redis.redis.image.tag | string | `"7.4.12"` |  |
| bootstrap.database.redis.sentinel.image.repository | string | `"harnesssecure/redis"` |  |
| bootstrap.database.redis.sentinel.image.tag | string | `"7.4.12"` |  |
| bootstrap.networking.nginx.controller.config.use-forwarded-headers | string | `"true"` |  |
| change-data-capture.config.ENV | string | `"SMP"` |  |
| fme-proxy.Split-Proxy-Chart.config.sealed.clientApiKeysKey | string | `"fmeProxyClientKey"` |  |
| fme-proxy.Split-Proxy-Chart.config.sealed.secretName | string | `"harness-shared-secrets"` |  |
| fme-proxy.Split-Proxy-Chart.config.useSealed | bool | `true` |  |
| gateway.config.ENABLE_BEARER_CACHE | string | `"true"` |  |
| gateway.config.ENV | string | `"SMP"` |  |
| gateway.jfr.image.digest | string | `""` |  |
| gateway.jfr.image.registry | string | `"docker.io"` |  |
| gateway.jfr.image.repository | string | `"busybox"` |  |
| gateway.jfr.image.tag | string | `"1.37.0"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_ADMIN_PORTAL_SECRET | string | `"jwtExternalServiceSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_DATA_HANDLER_SECRET | string | `"jwtDataHandlerSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_EXTERNAL_SERVICE_SECRET | string | `"jwtExternalServiceSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_MARKETPLACE_SECRET | string | `"jwtMarketPlaceSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_MULTI_AUTH_SECRET | string | `"jwtMultiAuthSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_PASSWORD_SECRET | string | `"jwtPasswordServiceSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_SSO_REDIRECT_SECRET | string | `"jwtSsoRedirectSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.JWT_ZENDESK_SECRET | string | `"jwtZendeskSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.LOG_SVC_GLOBAL_TOKEN | string | `"logServiceToken"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.NEXT_GEN_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].keys.TI_SVC_GLOBAL_TOKEN | string | `"tiSvcGlobalToken"` |  |
| gateway.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| harness-manager.config.ENV | string | `"SMP"` |  |
| harness-manager.config.RHS_ENABLED | string | `"true"` |  |
| harness-manager.featureFlags.ADDITIONAL | string | `""` | Additional Feature Flag |
| harness-manager.featureFlags.AR | string | `"HAR_UPLOAD_OPTIMIZE,HAR_TRIGGERS,HAR_SUPPORT_LOCAL_REGISTRY_AS_UPSTREAM_PROXY,HAR_ENABLED,HAR_AI_CHAT_BOT,PL_ALLOW_TO_SET_PUBLIC_ACCESS,HAR_DEPENDENCY_FIREWALL,HAR_DEPENDENCY_FIREWALL_GRAPH,HAR_CD_RUN_STEP"` | AR Feature Flags (activated when global.ar is enabled) |
| harness-manager.featureFlags.Base | string | `"ACCOUNT_BASIC_ROLE,APPLICATION_DROPDOWN_MULTISELECT,ASYNC_ARTIFACT_COLLECTION,AUDIT_TRAIL_UI,AZURE_CLOUD_PROVIDER_VALIDATION_ON_DELEGATE,AZURE_WEBAPP,CDC_SERVICE_DASHBOARD_REVAMP_NG,CDP_AWS_SAM,CDS_ALLOW_EXPRESSION_RESOLUTION_PIPELINE_ROLLBACK,CDS_AWS_CDK,CDS_CONTAINER_STEP_GROUP,CDS_ENABLE_NEW_PARAMETER_FIELD_PROCESSOR,CDS_GET_SERVICENOW_STANDARD_TEMPLATE,CDS_GITHUB_APP_AUTHENTICATION,CDS_HELM_FETCH_CHART_METADATA_NG,CDS_HELM_MULTIPLE_MANIFEST_SUPPORT_NG,CDS_HIDE_AIDA_RCA,CDS_IMPROVED_HELM_DEPLOYMENT_TRACKING,CDS_K8S_APPLY_MANIFEST_WITHOUT_SERVICE_NG,CDS_K8S_HELM_INSTANCE_SYNC_V2_NG,CDS_METHOD_INVOCATION_NEW_FLOW_EXPRESSION_ENGINE,CDS_NG_TRIGGER_MULTI_ARTIFACTS,CDS_OrgAccountLevelServiceEnvEnvGroup,CDS_REMOVE_TIME_BUCKET_GAPFILL_QUERY,CDS_SERVERLESS_V2,CDS_SERVICENOW_REFRESH_TOKEN_AUTH,CDS_SERVICE_OVERRIDES_2_0,CDS_SHELL_VARIABLES_EXPORT,CDS_SUPPORT_EXPRESSION_REMOTE_TERRAFORM_VAR_FILES_NG,CDS_TAS_NG,CD_NG_DOCKER_ARTIFACT_DIGEST,CD_NG_DYNAMIC_PROVISIONING_ENV_V2,CD_TRIGGER_V2,CIE_HOSTED_VMS,CI_OUTPUT_VARIABLES_AS_ENV,CODE_PRINCIPALS_SCOPED_LISTING,CODE_UI_MIGRATED_VERSION,CUSTOM_DASHBOARD,CUSTOM_MANIFEST,CVNG_METRIC_THRESHOLD,CVNG_TEMPLATE_MONITORED_SERVICE,CVNG_TEMPLATE_VERIFY_STEP,CV_FEEDBACKS,DISABLE_WINRM_COMMAND_ENCODING_NG,ELK_HEALTH_SOURCE,ENABLE_CERT_VALIDATION,ENABLE_K8_BUILDS,GDS_TIME_SERIES_SAVE_PER_MINUTE,GITHUB_WEBHOOK_AUTHENTICATION,GIT_ACCOUNT_SUPPORT,GIT_SYNC_NG,GRAPHQL,HELM_CHART_AS_ARTIFACT,HOSTED_BUILDS,JIRA_INTEGRATION,LOGS_V2_247,LOG_STREAMING_INTEGRATION,NEW_DEPLOYMENT_FREEZE,NG_CG_TASK_ASSIGNMENT_ISOLATION,NG_EXECUTION_INPUT,NG_HARNESS_APPROVAL,NG_SVC_ENV_REDESIGN,NG_TEMPLATES,NG_TEMPLATE_GITX,PIE_GIT_BI_DIRECTIONAL_SYNC,PIE_REVERSE_STAGE_ORDER_IN_POST_EXECUTION_ROLLBACK,PIE_STATIC_YAML_SCHEMA,PL_DISCOVERY_ENABLE,PL_FORCE_DELETE_CONNECTOR_SECRET,PL_MOVE_AZURE_ARM,PL_MOVE_PROJECTS_ACROSS_ORGS_DELEGATE,PL_MOVE_PROJECTS_BLOCK_EXECUTION,PL_MOVE_PROJECTS_CLOUD_FORMATION,PL_MOVE_PROJECTS_GITXWEBHOOK,PL_MOVE_PROJECTS_GRAPH_DELETE_EVENTS,PL_MOVE_PROJECTS_K8STRAFFICROUTINGINFO,PL_MOVE_PROJECTS_LICENSE_USAGE_DASHBOARDS,PL_MOVE_PROJECTS_OVERVIEW_DASHBOARDS,PL_MOVE_PROJECTS_PIPELINE_PMS,PL_MOVE_PROJECTS_STAND_ALONE_TRAFFIC_SHIFT_ROLLBACK_INFO,PL_MOVE_PROJECTS_TERRAFORM_TERRAGRUNT_CONFIG,PL_USE_SCOPE_INFO_FOR_CONNECTOR_ENTITY,PL_USE_SCOPE_INFO_FOR_CONNECTOR_ENTITY_V2,PL_USE_SCOPE_INFO_FOR_CONNECTOR_NG_HOST_ENTITY,PL_USE_SCOPE_INFO_FOR_DEPLOYMENT_STAGE_PLAN_CREATION_ENTITY,PL_USE_SCOPE_INFO_FOR_DEPLOYMENT_SUMMARY_ENTITY,PL_USE_SCOPE_INFO_FOR_ENV_ENTITY,PL_USE_SCOPE_INFO_FOR_ENV_GRP_ENTITY,PL_USE_SCOPE_INFO_FOR_INVITE_ENTITY,PL_USE_SCOPE_INFO_FOR_POLLING_DOCUMENT_ENTITY,PL_USE_SCOPE_INFO_FOR_TOKEN_ENTITY,PL_USE_SCOPE_INFO_FOR_USER_GROUP_ENTITY,PL_USE_SCOPE_INFO_FOR_USER_MEMBERSHIP_ENTITY,POLLING_INTERVAL_CONFIGURABLE,POST_PROD_ROLLBACK,RESOLVE_DEPLOYMENT_TAGS_BEFORE_EXECUTION,RESOURCE_CONSTRAINT_SCOPE_PIPELINE_ENABLED,SERVICE_DASHBOARD_V2,SKIP_ADDING_TRACK_LABEL_SELECTOR_IN_ROLLING,SPG_SIDENAV_COLLAPSE,SRM_ENABLE_HEALTHSOURCE_CLOUDWATCH_METRICS,SRM_HOST_SAMPLING_ENABLE,SRM_MICRO_FRONTEND,STACKDRIVER_SERVICEGUARD,TERRAFORM_AWS_CP_AUTHENTICATION,TIME_SERIES_SERVICEGUARD_V2,TIME_SERIES_WORKFLOW_V2,UPGRADE_JRE,USE_K8S_API_FOR_STEADY_STATE_CHECK,WEBHOOK_TRIGGER_AUTHORIZATION,HARNESS_TOKEN_INJECT,UDP_ENABLE_DASHBOARDS_2_0,UDP_DISABLE_DASHBOARDS_DATA_EXPORT,UDP_LOOKER_ENABLED"` | Base flags for all modules(enabled by Default) |
| harness-manager.featureFlags.CCM | string | `""` | CCM Feature Flags (activated when global.ccm is enabled) |
| harness-manager.featureFlags.CD | string | `"CDS_AUTO_APPROVAL,CDS_NG_TRIGGER_SELECTIVE_STAGE_EXECUTION,CDS_MOVE_PROJECT_ACROSS_ORGS_INSTANCE_NG_ENTITY,CDS_MOVE_PROJECT_ACROSS_ORGS_SERVICE_OVERRIDES_ENTITY,CDS_TERRAFORM_TERRAGRUNT_ENTITY_ID_V2_SUPPORT"` | CD Feature Flags (activated when global.cd is enabled) |
| harness-manager.featureFlags.CDB | string | `"NG_DASHBOARDS"` | Custom Dashboard Flags (activated when global.dashboards is enabled) |
| harness-manager.featureFlags.CHAOS | string | `"CHAOS_ENABLED"` | CHAOS Feature Flags (activated when global.chaos is enabled) |
| harness-manager.featureFlags.CI | string | `"CI_INDIRECT_LOG_UPLOAD"` | CI Feature Flags (activated when global.ci is enabled) |
| harness-manager.featureFlags.CODE | string | `"CODE_ENABLED,CODE_ENABLE_MFE_V2"` | CODE Feature Flags (activated when global.code is enabled) |
| harness-manager.featureFlags.DBOPS | string | `"DBOPS_ENABLED,CDS_NAV_2_0"` | DBOPS Feature Flag (activated when global.dbops is enabled) |
| harness-manager.featureFlags.FF | string | `"CFNG_ENABLED, FFM_ENABLE_FF_MODULE"` | FF Feature Flags (activated when global.ff is enabled) |
| harness-manager.featureFlags.GENAI | string | `"ML_ENABLE_AI_AGENTS"` | GENAI Feature Flags (activated when global.genai is enabled) |
| harness-manager.featureFlags.GitOps | string | `"GITOPS_ONPREM_ENABLED,CUSTOM_ARTIFACT_NG,SERVICE_DASHBOARD_V2,OPTIMIZED_GIT_FETCH_FILES,MULTI_SERVICE_INFRA,ENV_GROUP,NG_SVC_ENV_REDESIGN,GITOPS_ORG_LEVEL"` | GitOps Feature Flags (activated when global.gitops is enabled) |
| harness-manager.featureFlags.IDP | string | `"IDP_ENABLED,IDP_UI_API_BASED_RESTART"` | IDP Feature Flags |
| harness-manager.featureFlags.LICENSE | string | `"NG_LICENSES_ENABLED,VIEW_USAGE_ENABLED"` | Licensing flags |
| harness-manager.featureFlags.NG | string | `"ENABLE_DEFAULT_NG_EXPERIENCE_FOR_ONPREM,NEXT_GEN_ENABLED,NEW_LEFT_NAVBAR_SETTINGS,SPG_SIDENAV_COLLAPSE,PL_ENABLE_JIT_USER_PROVISION,CDS_NAV_2_0,PL_HIDE_ACCOUNT_EDITION_UI"` | NG Specific Feature Flags(activated when global.ng is enabled) |
| harness-manager.featureFlags.OPA | string | `"OPA_PIPELINE_GOVERNANCE,OPA_GIT_GOVERNANCE"` | OPA (activated when global.opa is enabled) |
| harness-manager.featureFlags.SAMLAutoAccept | string | `"AUTO_ACCEPT_SAML_ACCOUNT_INVITES,PL_NO_EMAIL_FOR_SAML_ACCOUNT_INVITES"` | AutoAccept Feature Flags |
| harness-manager.featureFlags.SDM | string | `"PL_DISCOVERY_ENABLE"` | - ServiceDiscoveryManager Feature Flags |
| harness-manager.featureFlags.SRM | string | `"CVNG_ENABLED"` | SRM Flags (activated when global.srm is enabled) |
| harness-manager.featureFlags.SSCA | string | `"SSCA_ENABLED,DEBEZIUM_ENABLED,SSCA_CDC_KAFKA_COMPONENT_METADATA,SSCA_CDC_KAFKA_INSTANCE_NG,SSCA_LICENSE_FAMILY_CLASSIFICATION,SCS_COMPONENT_ENRICHMENT"` | SSCA Feature Flags (activated when global.ssca is enabled) |
| harness-manager.featureFlags.STO | string | `"STO_BASELINE_REGEX,STO_STEP_PALETTE_BURP_ENTERPRISE,STO_STEP_PALETTE_CODEQL,STO_STEP_PALETTE_FOSSA,STO_STEP_PALETTE_GIT_LEAKS,STO_STEP_PALETTE_SEMGREP,STO_JIRA_PHASE_1"` | STO Feature Flags (activated when global.sto is enabled) |
| harness-manager.jfr.image.digest | string | `""` |  |
| harness-manager.jfr.image.registry | string | `"docker.io"` |  |
| harness-manager.jfr.image.repository | string | `"busybox"` |  |
| harness-manager.jfr.image.tag | string | `"1.37.0"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.COMMAND_LIBRARY_PUBLISHING_SECRET | string | `"commandLibraryPublishingSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.DELEGATE_SERVICE_MANAGEMENT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.DIRECTORY_SERVICE_SECRET | string | `"jwtDirectoryServiceSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.GENAI_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.JWT_TRACEABLE_SECRET | string | `"jwtTraceableSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.LOG_STREAMING_SERVICE_TOKEN | string | `"logServiceToken"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.MANAGER_TO_COMMAND_LIBRARY_SERVICE_SECRET | string | `"managerToCommandLibrarySecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.NEXT_GEN_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.PLATFORM_CONFIG_SERVICE_SECRET | string | `"platformConfigServiceSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.QUEUE_SERVICE_AUTH_TOKEN | string | `"queueServiceSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.SECRET_CONNECTOR_SERVICE_SECRET | string | `"secretConnectorServiceSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.VERIFICATION_SERVICE_SECRET | string | `"tiServiceToken"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtAidaCodeSecret | string | `"jwtAidaCodeSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtAuthSecret | string | `"jwtAuthSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtCannySecret | string | `"jwtCannySecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtDataHandlerSecret | string | `"jwtDataHandlerSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtExternalServiceSecret | string | `"jwtExternalServiceSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtIdentityServiceSecret | string | `"jwtIdentityServiceSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtMarketPlaceSecret | string | `"jwtMarketPlaceSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtMultiAuthSecret | string | `"jwtMultiAuthSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtNextGenManagerSecret | string | `"jwtNextGenManagerSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtPasswordSecret | string | `"jwtPasswordSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtRelicxSecret | string | `"jwtRelicxSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtSplitSecret | string | `"jwtSplitSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtSsoRedirectSecret | string | `"jwtSsoRedirectSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].keys.jwtZendeskSecret | string | `"jwtZendeskSecret"` |  |
| harness-manager.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| harness-manager.shutdownHooksEnabled | bool | `true` |  |
| log-service.config.ENV | string | `"SMP"` |  |
| log-service.secrets.smpSharedKubernetesSecrets[0].keys.LOG_SERVICE_GLOBAL_TOKEN | string | `"logServiceToken"` |  |
| log-service.secrets.smpSharedKubernetesSecrets[0].keys.LOG_SERVICE_JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| log-service.secrets.smpSharedKubernetesSecrets[0].keys.LOG_SERVICE_MANAGER_JWT_AUTH_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| log-service.secrets.smpSharedKubernetesSecrets[0].keys.LOG_SERVICE_PIPELINE_JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| log-service.secrets.smpSharedKubernetesSecrets[0].keys.LOG_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| log-service.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| looker.gatewayAPI.policies.clientTraffic.sectionName | string | `"https-looker"` |  |
| next-gen-ui.config.DEFAULT_HARNESS_AI_CONTAINER_IMAGE | string | `"harnesssecure/harness-ai-agent:latest"` |  |
| next-gen-ui.config.ENV | string | `"SMP"` |  |
| next-gen-ui.ingress.objects[0].annotations."nginx.ingress.kubernetes.io/use-regex" | string | `"true"` |  |
| next-gen-ui.ingress.objects[0].name | string | `"harness-ui"` |  |
| next-gen-ui.ingress.objects[0].paths[0].path | string | `"/(.*)"` |  |
| next-gen-ui.ingress.objects[0].when.not.key | string | `"global.cg.enabled"` |  |
| ng-auth-ui.config.ENV | string | `"SMP"` |  |
| ng-custom-dashboards.config.rhsEnabled | string | `"true"` |  |
| ng-custom-dashboards.secrets.smpSharedKubernetesSecrets[0].keys.AUTH_ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-custom-dashboards.secrets.smpSharedKubernetesSecrets[0].keys.AUTH_CCM_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-custom-dashboards.secrets.smpSharedKubernetesSecrets[0].keys.AUTH_CG_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-custom-dashboards.secrets.smpSharedKubernetesSecrets[0].keys.AUTH_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| ng-custom-dashboards.secrets.smpSharedKubernetesSecrets[0].keys.AUTH_NG_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-custom-dashboards.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-custom-dashboards.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| ng-dashboard-aggregator.config.RHS_ENABLED | string | `"true"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].keys.JWT_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].keys.MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].keys.NEXT_GEN_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].keys.PIPELINE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-dashboard-aggregator.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| ng-manager.config.ENV | string | `"SMP"` |  |
| ng-manager.config.RHS_ENABLED | string | `"true"` |  |
| ng-manager.jfr.image.digest | string | `""` |  |
| ng-manager.jfr.image.registry | string | `"docker.io"` |  |
| ng-manager.jfr.image.repository | string | `"busybox"` |  |
| ng-manager.jfr.image.tag | string | `"1.37.0"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.AIMLOPS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.APPSEC_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.CHAOS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.DBOPS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.DIRECTORY_SERVICE_SECRET | string | `"jwtDirectoryServiceSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.GITOPS_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_ARTIFACT_REGISTRY_WEBHOOK_SECRET | string | `"artifactRegistryWebhookSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_CODE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_CODE_WEBHOOK_SECRET | string | `"harnessCodeWebhookSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_ID_SERVICE_SECRET | string | `"harnessIdServiceSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_REGISTRY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_STATUSPAGE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.HSQS_AUTH_TOKEN | string | `"jwtSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.IACM_SERVICE_SECRET | string | `"iacmServiceToken"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.IDP_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.JWT_DATA_HANDLER_SECRET | string | `"jwtDataHandlerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.JWT_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.JWT_RELICX_SECRET | string | `"jwtRelicxSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.LOAD_TEST_MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.LOG_STREAMING_SERVICE_TOKEN | string | `"logServiceToken"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.NEXT_GEN_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.OPA_SERVER_SECRET | string | `"jwtAuthSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.PLATFORM_CONFIG_SERVICE_SECRET | string | `"platformConfigServiceSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.SERVICE_DISCOVERY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.TEMPLATE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].keys.USER_VERIFICATION_SECRET | string | `"userVerificationSecret"` |  |
| ng-manager.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| ng-manager.shutdownHooksEnabled | bool | `true` |  |
| pipeline-service.config.ENV | string | `"SMP"` |  |
| pipeline-service.config.PUBLISH_ADVISER_EVENT_FOR_CUSTOM_ADVISERS | string | `"true"` |  |
| pipeline-service.config.RHS_ENABLED | string | `"true"` |  |
| pipeline-service.jfr.image.digest | string | `""` |  |
| pipeline-service.jfr.image.registry | string | `"docker.io"` |  |
| pipeline-service.jfr.image.repository | string | `"busybox"` |  |
| pipeline-service.jfr.image.tag | string | `"1.37.0"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.AISRE_SERVICE_CLIENT_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.ANNOTATIONS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.CI_MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.CV_MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.FF_SERVER_API_KEY | string | `"platformAuthToken"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.FLEX_ENFORCEMENT_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.FME_SERVICE_CLIENT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_CODE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_ID_SERVICE_SECRET | string | `"harnessIdServiceSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_REGISTRY_JWT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.HSQS_AUTH_TOKEN | string | `"jwtSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.IACM_MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.IDP_SERVICE_SECRET | string | `"idpServiceSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.LOG_STREAMING_SERVICE_TOKEN | string | `"logServiceToken"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.NG_MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.NOTIFICATION_CLIENT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.OPA_SERVER_SECRET | string | `"jwtAuthSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.PIPELINE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.PLATFORM_CONFIG_SERVICE_SECRET | string | `"platformConfigServiceSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.QWIET_SERVICE_GLOBAL_TOKEN | string | `"stoServiceToken"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.SECRET_CONNECTOR_SERVICE_SECRET | string | `"secretConnectorServiceSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.SSCA_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.STO_MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].keys.TEMPLATE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| pipeline-service.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| pipeline-service.shutdownHooksEnabled | bool | `true` |  |
| platform-service.config.ENV | string | `"SMP"` |  |
| platform-service.config.RHS_ENABLED | string | `"true"` |  |
| platform-service.jfr.image.digest | string | `""` |  |
| platform-service.jfr.image.registry | string | `"docker.io"` |  |
| platform-service.jfr.image.repository | string | `"busybox"` |  |
| platform-service.jfr.image.tag | string | `"1.37.0"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.APPSEC_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.CDE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.CE_NEXTGEN_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.CHAOS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.CODE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.DBOPS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.FF_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.FME_SERVICE_CLIENT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.GITOPS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.HAR_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.IDP_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.NEXT_GEN_MANAGER_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.NOTIFICATION_CLIENT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.OPA_SERVER_SECRET | string | `"jwtAuthSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.PIPELINE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.PLATFORM_CONFIG_SERVICE_SECRET | string | `"platformConfigServiceSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_GROUP_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.SECRET_CONNECTOR_SERVICE_SECRET | string | `"secretConnectorServiceSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].keys.TEMPLATE_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| platform-service.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| platform-ui.config.ENV | string | `"SMP"` |  |
| policy-mgmt.config.RHS_ENABLED | string | `"true"` |  |
| policy-mgmt.secrets.smpSharedKubernetesSecrets[0].keys.APP_INTERNAL_TOKEN_JWT_SECRET | string | `"jwtAuthSecret"` |  |
| policy-mgmt.secrets.smpSharedKubernetesSecrets[0].keys.APP_NEXT_GEN_MANAGER_JWT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| policy-mgmt.secrets.smpSharedKubernetesSecrets[0].keys.APP_TOKEN_JWT_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| policy-mgmt.secrets.smpSharedKubernetesSecrets[0].keys.HARNESS_SERVICES_PIPELINE_JWT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| policy-mgmt.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| policy-mgmt.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| queue-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_SECRET | string | `"jwtSecret"` |  |
| queue-service.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| resource-hierarchy-service.config.ACCESS_CONTROL_BASE_URL | string | `"http://access-control:9006/api/"` |  |
| resource-hierarchy-service.jfr.image.digest | string | `""` |  |
| resource-hierarchy-service.jfr.image.registry | string | `"docker.io"` |  |
| resource-hierarchy-service.jfr.image.repository | string | `"busybox"` |  |
| resource-hierarchy-service.jfr.image.tag | string | `"1.37.0"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].keys.MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].keys.PLATFORM_CONFIG_SERVICE_SECRET | string | `"platformConfigServiceSecret"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].keys.SECRET_CONNECTOR_SERVICE_SECRET | string | `"secretConnectorServiceSecret"` |  |
| resource-hierarchy-service.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| service-discovery-manager.config.RHS_ENABLED | string | `"true"` |  |
| service-discovery-manager.secrets.smpSharedKubernetesSecrets[0].keys.ACL_JWT_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| service-discovery-manager.secrets.smpSharedKubernetesSecrets[0].keys.JWT_SECRET | string | `"jwtAuthSecret"` |  |
| service-discovery-manager.secrets.smpSharedKubernetesSecrets[0].keys.LOG_SERVICE_SECRET | string | `"logServiceToken"` |  |
| service-discovery-manager.secrets.smpSharedKubernetesSecrets[0].keys.NG_JWT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| service-discovery-manager.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| service-discovery-manager.secrets.smpSharedKubernetesSecrets[0].keys.SERVICE_DISCOVERY_JWT_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| service-discovery-manager.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |
| template-service.config.BUNDLED_GLOBAL_TEMPLATES_ENABLED | string | `"true"` |  |
| template-service.config.DEPLOY_MODE | string | `"KUBERNETES_ONPREM"` |  |
| template-service.config.ENV | string | `"SMP"` |  |
| template-service.config.GLOBAL_TEMPLATE_ENABLED | string | `"false"` |  |
| template-service.config.RHS_ENABLED | string | `"true"` |  |
| template-service.jfr.image.digest | string | `""` |  |
| template-service.jfr.image.registry | string | `"docker.io"` |  |
| template-service.jfr.image.repository | string | `"busybox"` |  |
| template-service.jfr.image.tag | string | `"1.37.0"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.ACCESS_CONTROL_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.CVNG_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.HSQS_AUTH_TOKEN | string | `"queueServiceSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.IACM_SERVICE_GLOBAL_TOKEN | string | `"iacmServiceToken"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_AUTH_SECRET | string | `"jwtAuthSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.JWT_IDENTITY_SERVICE_SECRET | string | `"jwtIdentityServiceSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.NG_MANAGER_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.OPA_SERVER_SECRET | string | `"jwtAuthSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.PLATFORM_CONFIG_SERVICE_SECRET | string | `"platformConfigServiceSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.RESOURCE_HIERARCHY_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.SECRET_CONNECTOR_SERVICE_SECRET | string | `"secretConnectorServiceSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].keys.VMS_SERVICE_SECRET | string | `"jwtNextGenManagerSecret"` |  |
| template-service.secrets.smpSharedKubernetesSecrets[0].secretName | string | `"harness-shared-secrets"` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.16.1](https://github.com/norwoodj/helm-docs/releases/v1.16.1)

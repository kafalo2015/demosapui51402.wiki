# IF_REST_RESOURCE~GET

  method IF_REST_RESOURCE~GET.
*CALL METHOD SUPER->IF_REST_RESOURCE~GET

    TYPES: BEGIN OF ty_result,
             results TYPE ztt_charg_validation,
           END OF ty_result.

    DATA:
          json_string TYPE string,
          lo_entity   TYPE REF TO if_rest_entity,
          lv_result   TYPE  ty_result.

    lv_result-results = NEW zcl_pcf_charge_cam( )->get_chargement_validation_msg( ).
    json_string = NEW /ui2/cl_json( )->serialize( data = lv_result pretty_name = /ui2/cl_json=>pretty_mode-camel_case ).
    lo_entity = mo_response->create_entity( ).
    lo_entity->set_content_type( iv_media_type = if_rest_media_type=>gc_appl_json ).
    lo_entity->set_string_data( json_string ).
    mo_response->set_status( cl_rest_status_code=>gc_success_ok ).

  endmethod.


## IF_REST_RESOURCE~POST

  method IF_REST_RESOURCE~POST.
*CALL METHOD SUPER->IF_REST_RESOURCE~POST
*  EXPORTING
*    IO_ENTITY =
*
    TYPES:
      BEGIN OF ty_chargement_um,
        quai1   TYPE zpcf_quai1,
        codum   TYPE exidv,
        msgid   TYPE string,
        aenam   TYPE aenam,
        errdt   TYPE co_fwdat,
        errzt   TYPE co_fwzet,
        choice  TYPE boolean,
        result  TYPE string,
      END OF ty_chargement_um.

 CONSTANTS :
*   // Constantes des validations( warning check) de Warning ou Validation de choix (choice check)
*   // TODO -> Si le paramètre checkid envoy& à l'aPI par l'application SAPUI5 ne correspond à un aucune de ces constantes, alors il faut renvoyé un message d'erreur
    BEGIN OF check_id,
    dechargement_choice     TYPE string VALUE 'dechargement_choice',
    qtitenostandard_warning TYPE string VALUE 'qtitenostandard_warning',
    nonrespectordre_warning TYPE string VALUE 'nonrespectordre_warning',
    END OF  check_id.
*  // Variables
    DATA ls_chargement_um             TYPE ty_chargement_um.     "// Stocke les entrées/sorties API
    DATA lv_exception_text            TYPE string.               "// Paramètre entrée Classe métier
    DATA lv_warning_choice_validated  TYPE zty_chargement_check. "//Paramètre sortie Classe métier
* // Récupération des paramètres d'entrées de l'API

    DATA(lv_request_body)   =  mo_request->get_entity( )->get_string_data( ).                "//Utile si on récupère des paramètres via le request body
    ls_chargement_um-quai1  =  mo_request->get_header_field( EXPORTING iv_name = 'quai1').
    ls_chargement_um-codum  =  mo_request->get_header_field( EXPORTING iv_name = 'codum').
    ls_chargement_um-msgid  =  mo_request->get_header_field( EXPORTING iv_name = 'msgid'). "//TODO => Remplacer le check_number par check_id
    ls_chargement_um-choice =  mo_request->get_header_field( EXPORTING iv_name = 'choice').

    ls_chargement_um-aenam   =  mo_request->get_header_field( EXPORTING iv_name = 'aenam').
    DATA(lv_errdt) =  mo_request->get_header_field( EXPORTING iv_name = 'errdt').
    DATA(lv_errzt) =  mo_request->get_header_field( EXPORTING iv_name = 'errzt').

    CONCATENATE lv_errdt+0(4)  lv_errdt+5(2)  lv_errdt+8(2)  INTO ls_chargement_um-errdt.
    CONCATENATE lv_errzt+0(2)  lv_errzt+3(2)  lv_errzt+6(2)  INTO ls_chargement_um-errzt.

*    /ui2/cl_json=>deserialize( EXPORTING json = lv_request_body                         "Utile uniquement si on passe les paramètres dans le body
*                              CHANGING data = ls_chargement ).
*  // Instantiation de la classe Métier de Traitement
    DATA(lo_charg_cam) = NEW zcl_pcf_charge_cam( ).
*--------------------GESTION ERREURS PARAMETRES ENTREE BEGIN -------------------------------
*   IF  ls_chargement_um-check_id IS INITIAL.
**      RAISE EXCEPTION TYPE cx_rest_resource_exception
**        EXPORTING
**          status_code    = cl_rest_status_code=>gc_client_error_bad_request
**          request_method = if_rest_request=>gc_method_post.
**
**           DATA(lo_entity) = mo_response->create_entity( ).
**          lo_entity->set_content_type( if_rest_media_type=>gc_appl_json ).
**          ls_chargement-result = ''.
**          lo_entity->set_string_data( /ui2/cl_json=>serialize( ls_chargement ) ).
**          mo_response->set_status( cl_rest_status_code=>gc_client_error_not_found ).
***ENDIF
*--------------------GESTION ERREURS PARAMETRES ENTREE END-------------------------------
*        ls_chargement_um-quai1 =  |{ ls_chargement_um-quai1  CASE = UPPER }|  .

        lv_warning_choice_validated-check_id     =  ls_chargement_um-msgid.
        lv_warning_choice_validated-check_choice =  ls_chargement_um-choice.
        lv_warning_choice_validated-aenam        =  ls_chargement_um-aenam.
        lv_warning_choice_validated-errdt        =  ls_chargement_um-errdt .
        lv_warning_choice_validated-errzt        =  ls_chargement_um-errzt .

*        ls_chargement_um-quai1  =  'QUAI' && ls_chargement_um-quai1.

*        TODO=> Flaggé la validation dans la table  zpcf_lm05_err (Identifié avec les clés primaires)
                  "Voir si on stocke le format externe/interne?

        CALL FUNCTION 'Z_PCF_CHA_UMSCHA_RFID'
          EXPORTING
            i_cb_um                      =  ls_chargement_um-codum
            i_quai1                      =  ls_chargement_um-quai1
            i_only_ctrl                  =  'X'
            is_warning_choice_validated  =  lv_warning_choice_validated
         IMPORTING
           e_exception_txt                = lv_exception_text.

*TODO => Remettre la gestion des erreurs
          ls_chargement_um-result = lv_exception_text.
          DATA(lo_entity) = mo_response->create_entity( ).
          lo_entity->set_content_type( if_rest_media_type=>gc_appl_json ).
          lo_entity->set_string_data( /ui2/cl_json=>serialize( ls_chargement_um ) ).

*          IF  lv_exception_text IS INITIAL.
               mo_response->set_status( cl_rest_status_code=>gc_success_ok ).
*          ELSE.
*                mo_response->set_status( cl_rest_status_code=>gc_client_error_not_found ).
*          ENDIF.

  ENDMETHOD.

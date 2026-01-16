# GET_CHARGEMENT_VALIDATION_MSG# 
  METHOD get_chargement_validation_msg.
    DATA lt_current_charg           TYPE ztt_charg.
    DATA ls_charg                        TYPE zty_charg.
    DATA lt_charg_all                   TYPE ztt_charg_validation.
    DATA lt_charg_all_v2                   TYPE ztt_charg_validation.
    DATA ls_charg_validation      TYPE zty_charg_validation.
    DATA lt_validation_msg         TYPE SORTED TABLE OF  zpcf_lm05_err WITH NON-UNIQUE  KEY tknum.
    DATA lv_quai_number            TYPE i.
    DATA lv_quai_number_string TYPE string.
* --------------------- ETAPE 1  Récupération des chargements en cours les plus récents------------------------------------------------------------------
    SELECT  zpcf_lm05_ent~quai1 AS quai,  MAX( zpcf_lm05_ent~datcre )  AS date_creation, MAX( zpcf_lm05_ent~heucre ) AS heure_creation
    FROM vttk
    INNER JOIN zpcf_lm05_ent
    ON vttk~tknum = zpcf_lm05_ent~tknum
    INTO CORRESPONDING FIELDS OF TABLE @lt_current_charg[]
    WHERE      vttk~tplst  = @gc_tplst_pc04
    AND           vttk~sttrg = @gc_sttrg_startloading                                  "Statut global du transport = 3 'Début de chargement'
    GROUP BY quai1
    ORDER BY quai1 ASCENDING.

*  TODO->REFAIRE ETAPE 2 ET 3 -> L'ALGO EST TROP COMPLIQUE il faut faire un all entries avec la table t_current_charg de l'étape 1
* --------------------- ETAPE 2 Récupération des chargements en cours sans group by -----------------------------------------------------------------------------------------------------------------------------------------------
    SELECT zpcf_lm05_ent~tknum AS numtransport, zpcf_lm05_ent~quai1 AS quai,
                 zpcf_lm05_ent~datcre  AS date_creation,  zpcf_lm05_ent~heucre AS heure_creation
    FROM vttk
    INNER JOIN zpcf_lm05_ent
    ON vttk~tknum = zpcf_lm05_ent~tknum
    INTO CORRESPONDING FIELDS OF TABLE @lt_charg_all[]
    WHERE          vttk~tplst = @gc_tplst_pc04
    AND               vttk~sttrg = @gc_sttrg_startloading              "Statut global du transport = 3 'Début de chargement'
    ORDER BY      quai1.

*  => TODO => A tester vérifier que les données dans  lt_charg_all_v2[] permettent de continuer le traitement sans l'étape 3
*      SELECT zpcf_lm05_ent~tknum AS numtransport, zpcf_lm05_ent~quai1 AS quai,
*                 zpcf_lm05_ent~datcre  AS date_creation,  zpcf_lm05_ent~heucre AS heure_creation
*    FROM vttk
*    INNER JOIN zpcf_lm05_ent
*    ON vttk~tknum = zpcf_lm05_ent~tknum
*    INTO CORRESPONDING FIELDS OF TABLE @lt_charg_all_v2[]
*    FOR ALL ENTRIES IN  @lt_current_charg[]
*    WHERE          zpcf_lm05_ent~tknum = @lt_current_charg-numtransport
*    AND              vttk~tplst = @gc_tplst_pc04
*    AND              vttk~sttrg = @gc_sttrg_startloading.           "Statut global du transport = 3 'Début de chargement'

* --------------------- ETAPE 3:Récupération des données supplementaires stockées dans charg_all----------------------------------------------------------------------------------
    LOOP AT lt_current_charg[] ASSIGNING FIELD-SYMBOL(<fs_current_charg_quai>).
      READ TABLE lt_charg_all[] ASSIGNING FIELD-SYMBOL(<fs_chargment_all>)
           WITH KEY  date_creation   = <fs_current_charg_quai>-date_creation
                             heure_creation  = <fs_current_charg_quai>-heure_creation
                             quai                   = <fs_current_charg_quai>-quai .
      MOVE-CORRESPONDING <fs_chargment_all> TO <fs_current_charg_quai>.    "On alimente les champs supplémentaires non récupéres à l'étape 1 (numéro de transport par exemple)
    ENDLOOP.
* --------------------- ETAPE4: Récupération des messages de validation(Possibilité de récupérer à l'étape 2)----------------------------------------------------------------------------------------
    SELECT         *
    FROM          zpcf_lm05_err
    INTO CORRESPONDING FIELDS OF TABLE @lt_validation_msg
    FOR ALL ENTRIES IN  @lt_current_charg[]
    WHERE tknum = @lt_current_charg-numtransport
    AND     quai1  =  @lt_current_charg-quai
    AND   ( msg_type = 'C' OR msg_type = 'V')
    AND   validated NE  'X'.                                         "On ne récupère que les messages n'ayant pas été validés
* --------------------- ETAPE 4 : Alimentation de la table de résultat   ret_t_charg_valid_msg--------------------------------------------------------------------------------
    CLEAR ls_charg.
    lv_quai_number = 8.
    DO 8 TIMES.
      lv_quai_number_string = |{ CONV string( lv_quai_number ) WIDTH = 2 ALPHA = IN }|.
      READ TABLE lt_current_charg WITH KEY quai = 'QUAI' &&  lv_quai_number_string ASSIGNING FIELD-SYMBOL(<current_chargement_quai>).
      IF sy-subrc = 0.
        ls_charg_validation-numtransport =  <current_chargement_quai>-numtransport.
        ls_charg_validation-quai                 =  <current_chargement_quai>-quai.
        DATA(lt_filtered) =   FILTER #( lt_validation_msg WHERE tknum = <current_chargement_quai>-numtransport ).   "Récupération des validations du transport
        ls_charg_validation-t_validation_msg = lt_filtered.
        APPEND   ls_charg_validation TO ret_t_charg_valid_msg[].
      ELSE.
        APPEND INITIAL LINE TO ret_t_charg_valid_msg ASSIGNING FIELD-SYMBOL(<newline>).
        <newline>-quai = 'QUAI' && lv_quai_number_string .
      ENDIF.
      lv_quai_number = lv_quai_number + 1.
    ENDDO.

  ENDMETHOD.

# FUNCTION MODUKE Z_PCF_CHA_UMSCHA_RFID

FUNCTION z_pcf_cha_umscha_rfid.
*"----------------------------------------------------------------------
*"*"Interface locale :
*"  IMPORTING
*"     VALUE(I_CB_UM) TYPE  CHAR20
*"     VALUE(I_QUAI1) TYPE  ZPCF_QUAI1
*"     VALUE(I_ONLY_CTRL) TYPE  BOOLEAN
*"     VALUE(IS_WARNING_CHOICE_VALIDATED) TYPE  ZTY_CHARGEMENT_CHECK
*"  EXPORTING
*"     VALUE(E_EXCEPTION_TXT) TYPE  STRING
*"----------------------------------------------------------------------

   DATA  lt_tvarvc  TYPE TABLE OF tvarvc.

  DATA(o_charg) = NEW zcl_pcf_charge_cam( ).
  DATA(lv_tknum) = o_charg->get_quai_current_transport( iv_quai1 = i_quai1 ).

  i_cb_um = |{ i_cb_um ALPHA = IN }|.
  lv_tknum = |{ lv_tknum ALPHA = IN }|.

  TRY.
      o_charg->um_chargement_ctrl( EXPORTING
                             iv_tknum                     = lv_tknum
                             iv_code_barre_um     =  i_cb_um
                             iv_code_matricule      = sy-uname
                             iv_quai1                      = i_quai1
                             is_warning_choice_validated  = is_warning_choice_validated
                             IMPORTING
                              ev_exception_text  =  e_exception_txt
                              ev_codum               =  DATA(lv_codum)
                              ev_typmag              =  DATA(lv_tmapri)
                              ev_emplac               =  DATA(lv_emppri)
                              ev_codart                 =  DATA(lv_codart)
                              ev_codssp                =  DATA(lv_codssp)
                              ev_numssp               =  DATA(lv_numssp)
                              ev_typum                 =  DATA(lv_typum)
                              ev_typpro                 =  DATA(lv_typpro)
                              ev_qtestk                  =  DATA(lv_qtestk)
                              ev_coduni                 =  DATA(lv_coduni)
                              ev_qtestd                  =  DATA(lv_qtestd)
                              ev_divisi                   =  DATA(lv_divisi)
                              ev_codmag              =  DATA(lv_codmag)
                              ev_numlot                =  DATA(lv_numlot)
                              ev_numlivraison       =  DATA(lv_numliv)
                              et_postum                =  DATA(lt_postum2)
                         ).

      CHECK i_only_ctrl = ''.
*             TODO=>Appeler le code de chargement des UM que si only_ctrl n'est pas flaggé
*              On vérifie si le quai est autorisé en tvarvc
      SELECT low
      FROM   tvarvc
      INTO CORRESPONDING FIELDS OF TABLE lt_tvarvc
      WHERE name EQ 'ZPCF_QUAIS_AUTORISES'.

      READ TABLE lt_tvarvc[] WITH KEY low = i_quai1 TRANSPORTING NO FIELDS.

      IF  sy-subrc = 0.                                                                 "Si le quai est autorisé en tvarvc alors on lance le chargement du quai
        CALL METHOD o_charg->um_chargement_usercde
          EXPORTING
            i_tknum                = lv_tknum
            i_quai1                = i_quai1
            i_codum                = i_cb_um
            i_numlivraison         = lv_numliv
            i_uname                = sy-uname                                       "TODO => A vérifier
          IMPORTING
            ev_ordre_transfert_wm  = DATA(lv_ot_wm)
            ev_ordre_transfert_liv = DATA(lv_ot_liv)
            ev_exception_text      = e_exception_txt
            ev_nontermine          = DATA(lv_nontermine)
            ev_nb_um_ch            = DATA(lv_nb_um_ch)
            ev_nb_um_ac            = DATA(lv_nb_um_ac).
      ELSE.
             RAISE EXCEPTION TYPE zcx_chargement_cam
                  EXPORTING
                  textid               =  zcx_chargement_cam=>zcx_chargement_um_charg_autho
                  ws_notification  =  'X'
                  type_message   = 'E'
                  action               = 'chargement'
                  numtransport    = lv_tknum
                  quai1                = i_quai1
                  codum              = i_cb_um.
      ENDIF.

    CATCH zcx_chargement_cam INTO DATA(lo_cx_chargement).
           o_charg->send_amc_message_producer_text(
                        i_tknum            =  lo_cx_chargement->numtransport
                        i_quai1             =  lo_cx_chargement->quai1
                        i_codum           =  lo_cx_chargement->codum
                        i_msg_type       =  lo_cx_chargement->type_message
                        i_action            =  lo_cx_chargement->action
                        i_exception_txt  =  lo_cx_chargement->get_text( )     ).

                      e_exception_txt = lo_cx_chargement->get_text( ).
  ENDTRY.
ENDFUNCTION.


# UM_CHARGEMENT_CTRL

  METHOD um_chargement_ctrl.
    DATA:
      lv_numtransport_external      TYPE tknum,
      lv_codum_external                  TYPE exidv,
      lv_tmacam                               TYPE lgtyp,                               " Type magasin pour camion
      lv_empcam                              TYPE lgpla,                               " Emplacement pour camion
      lv_imptra                                 TYPE char30,
      lv_impcli                                  TYPE char30,
      lv_codebarre_emplac_charg TYPE char12,
      ls_cha_log                               TYPE zcl_pcf_charge_cam=>ty_chalog,
      lv_message_sent                    TYPE string.

    TRY.
        me->initialization( IMPORTING ev_tmacam = lv_tmacam
                                                             ev_empcam = lv_empcam ).

        gv_emplacement_camion = lv_empcam.
        gv_typemag_camion         = lv_tmacam.
        gv_numtransport               = iv_tknum.
        gv_code_matricule            = iv_code_matricule.
        gv_emplacement_charg    = iv_quai1.

        me->um_status( IMPORTING e_nb_um_ch      = ev_nb_um_ch
                                                        e_nb_um_ac       =  ev_nb_um_ac
                                                        ev_non_termine =   ev_nontermine ).
        me->um_ctrl( EXPORTING
                                                    iv_quai1                                   =  iv_quai1
                                                    i_cab_um                                 =  iv_code_barre_um
                                                    i_tknum                                    =  iv_tknum
                                                     is_warning_choice_validated =  is_warning_choice_validated
                                IMPORTING
                                                    ev_codum                 = ev_codum
                                                    ev_typmag               = ev_typmag
                                                    ev_emplac                = ev_emplac
                                                    ev_codart                 = ev_codart
                                                    ev_codssp                = ev_codssp
                                                    ev_numssp               = ev_numssp
                                                    ev_typum                 = ev_typum
                                                    ev_typpro                = ev_typpro
                                                    ev_qtestk                 = ev_qtestk
                                                    ev_codeuni              = ev_coduni
                                                    ev_qtestd                 = ev_qtestd
                                                    ev_divisi                   = ev_divisi
                                                    ev_codmag              = ev_codmag
                                                    ev_numlot                = ev_numlot
                                                    ev_numlivraison       = ev_numlivraison
                                                    ev_numcde               = DATA(lv_numcde)
                                                    et_postum                = et_postum
                                                    ev_exception_text    = ev_exception_text ) .

        me->um_status( IMPORTING e_nb_um_ch = ev_nb_um_ch
                                                        e_nb_um_ac =  ev_nb_um_ac
                                                        ev_non_termine =   ev_nontermine ).

        lv_codum_external = |{ ev_codum ALPHA = OUT }|.
        lv_numtransport_external = |{ iv_tknum ALPHA = OUT }|.

*        IF ( is_warning_choice_validated-check_id <> check_id-dechargement_choice ).     "// Pour des tests unitaires ne pas afficher les notifications de contrôle de chargement si on a validé un déchargement
        MESSAGE i031(zcharg_trsp) INTO ev_exception_text.
*        DATA(l_time) = |{ sy-uzeit TIME = ISO }|.
*        DATA(msg_txt) = l_time && ` ` && 'USER(' && sy-uname  && ')'  && ` ` && 'QUAI(' && iv_quai1 && ')'  && ` ` && 'TRANSPORT(' &&  lv_numtransport_external && '): ' &&  ` ` && ev_exception_text .
*        lv_message_sent =  '{"type_msg":"information","msg_txt":"' && msg_txt && '","quai":"' && iv_quai1 && '","um":"' &&  lv_codum_external &&
*        '","action":"chargement","transport":"' &&   lv_numtransport_external &&'","user":"' && sy-uname &&'","time":"' && l_time &&'"}'.
*        me->send_amc_message_producer_text( i_message = lv_message_sent ).
                me->send_amc_message_producer_text(
                                                                           i_tknum            = lv_numtransport_external
                                                                           i_quai1             = iv_quai1
                                                                           i_codum           = lv_codum_external
                                                                           i_msg_type       = 'I'

                                                                           i_action             = 'chargement'
                                                                           i_exception_txt = ev_exception_text          ).
*        ENDIF.
      CATCH zcx_chargement_cam INTO DATA(lo_cx_chargement).
        DATA(lv_typemessage) = lo_cx_chargement->type_message.
        DATA(lv_check_id) = lo_cx_chargement->check_id.
        lv_codum_external             = |{ iv_code_barre_um ALPHA = OUT }|.
        lv_numtransport_external = |{ iv_tknum ALPHA = OUT }|.
*--------Envoi des notifications vers Application Chargement ----------------------------------------------------------------------------------------
       IF lo_cx_chargement->ws_notification = 'X'.
*          l_time = |{ sy-uzeit TIME = ISO }|.
*          msg_txt = l_time && ` ` && 'USER(' && sy-uname  && ')'  && ` ` && 'QUAI(' && iv_quai1 && ')'  && ` ` && 'TRANSPORT(' &&  lv_numtransport_external && '): ' &&  ` ` && lo_cx_chargement->get_text( ) .
*          lv_message_sent =  '{"type_msg":"' && lo_cx_chargement->type_message && '","msg_txt":"' && msg_txt && '","quai":"' && iv_quai1 && '","um":"' &&  lv_codum_external &&
*          '","action":"chargement","transport":"' &&   lv_numtransport_external &&'","user":"' && sy-uname &&'","time":"' && l_time &&'","checknumber":"","checkid":"' && lv_check_id && '"}'.
*          me->send_amc_message_producer_text( i_message = lv_message_sent ).
                       me->send_amc_message_producer_text(
                                                                           i_tknum            = lv_numtransport_external
                                                                           i_quai1             = iv_quai1
                                                                           i_codum           = lv_codum_external
                                                                           i_msg_type       = lo_cx_chargement->type_message
                                                                           i_checkid           = lo_cx_chargement->check_id
                                                                           i_action             = 'chargement'
                                                                           i_exception_txt = lo_cx_chargement->get_text( )          ).
       ENDIF.

*--------Stockage des dans les tables de log ---------------------------------------------------------------------------------------------------------------
       IF  ( lo_cx_chargement->save_log = 'X' ) .
          CLEAR ls_cha_log.
          ls_cha_log-emplac    = iv_quai1.
          ls_cha_log-codum     = iv_code_barre_um .
          ls_cha_log-numliv     = lo_cx_chargement->numlivraison.
          ls_cha_log-messag    = lo_cx_chargement->get_text( ).
          ls_cha_log-msg_type = lo_cx_chargement->type_message.
          ls_cha_log-msg_id     = lo_cx_chargement->check_id .
          ls_cha_log-validated  = lo_cx_chargement->validated .
          me->alim_zpcf_lm05_err( EXPORTING
                                                      i_cha_log              = ls_cha_log
                                                      i_code_matricule = iv_code_matricule
                                                      i_num_transport   =  iv_tknum ).
        ENDIF.
        "Renvoi du message à l'API
        ev_exception_text = lo_cx_chargement->get_text( ).

        RAISE EXCEPTION TYPE zcx_chargement_cam
        EXPORTING
          textid                     = lo_cx_chargement->textid
          type_message         = lo_cx_chargement->type_message
          check_id                  = lo_cx_chargement->check_id
          save_log                  = ''
          ws_notification         = ''
          numtransport          = lo_cx_chargement->numtransport
          emplacement_charg =  lo_cx_chargement->emplacement_charg
          codum                    =  lo_cx_chargement->codum.
    ENDTRY.
  ENDMETHOD.

